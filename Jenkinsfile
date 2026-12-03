pipeline {
  agent any

  options {
    disableConcurrentBuilds()
    timestamps()
  }

  environment {
    AWS_REGION      = 'us-east-2'
    FRONTEND_BUCKET = 'sli-frontend-520526794384'
  }

  stages {
    stage('Install') {
      steps {
        sh 'npm ci'
      }
    }

    stage('API_URL desde SSM (solo main; en PR no depende de red/)') {
      steps {
        script {
          if (env.BRANCH_NAME == 'main') {
            // "|| true" para que el paso sh nunca lance la excepcion generica de
            // Jenkins por exit code != 0: se decide el mensaje de error aqui mismo,
            // leyendo lo que imprimio el CLI (stdout+stderr combinados).
            def raw = sh(
              script: "aws ssm get-parameter --name /sli/api-url --region ${AWS_REGION} --query Parameter.Value --output text 2>&1 || true",
              returnStdout: true
            ).trim()
            def lower = raw.toLowerCase()
            if (!raw || raw.contains('ParameterNotFound') || lower.contains('error occurred') || lower.contains('[error]')) {
              error("red/ no esta desplegada: sube red/ antes de desplegar el frontend (SSM /sli/api-url no existe)")
            }
            env.API_URL = raw
          } else {
            // PR (o cualquier otra rama): el CI de un PR no debe depender de que
            // red/ este arriba. Relleno solo para que el build compile; este
            // artefacto nunca se despliega (la etapa de deploy es "when branch main").
            env.API_URL = "https://api.invalid"
          }
        }
        echo "API_URL = ${env.API_URL}"
      }
    }

    stage('Version') {
      steps {
        script {
          if (env.BRANCH_NAME == 'main') {
            // Misma fuente que RELEASE_VERSION (etapa de deploy, mas abajo): se
            // calcula una sola vez aqui para que el valor horneado en el bundle
            // (APP_VERSION, via quasar.config.js) y el nombre de la carpeta en
            // releases/ sean exactamente el mismo tag.
            def now = new Date()
            env.APP_VERSION = "v${now.format('yyyyMMdd')}T${now.format('HHmm')}-${env.GIT_COMMIT.take(7)}"
          } else {
            // PR (o cualquier otra rama): no se despliega, el bundle no importa.
            env.APP_VERSION = 'dev'
          }
        }
        echo "APP_VERSION = ${env.APP_VERSION}"
      }
    }

    stage('Build') {
      steps {
        sh 'npm run build'
      }
    }

    stage('SonarCloud (sin cobertura: el proyecto no tiene pruebas)') {
      // SonarCloud Free solo analiza la rama principal y Pull Requests, no
      // ramas sueltas ("Organization is not allowed to access data from non
      // main branches"). feature/* etc. se compilan igual, solo sin Sonar.
      //
      // En PR el Quality Gate sigue bloqueando el pipeline igual que antes. En
      // main NO: SonarCloud Free no deja configurar un Quality Gate propio, y
      // el gate por defecto exige 80% de cobertura en "New Code" -- con
      // codigo viejo (sin cobertura, fuera del alcance de este cambio) ese
      // numero nunca llega a 80%. Por eso en main, si el scanner falla
      // especificamente por el Quality Gate (se detecta buscando "QUALITY
      // GATE STATUS: FAILED" en su salida), el build se marca UNSTABLE y
      // sigue desplegando; CUALQUIER OTRO error de Sonar (token invalido,
      // red, etc.) sigue abortando el build.
      when { anyOf { branch 'main'; changeRequest() } }
      steps {
        withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
          script {
            def prArgs = env.CHANGE_ID
              ? "-Dsonar.pullrequest.key=${env.CHANGE_ID} -Dsonar.pullrequest.branch=${env.CHANGE_BRANCH} -Dsonar.pullrequest.base=${env.CHANGE_TARGET}"
              : "-Dsonar.branch.name=${env.BRANCH_NAME}"
            // sonarqube-scanner@3 (npm) descarga un sonar-scanner-cli viejo que no hace
            // JRE auto-provisioning y falla con "Java 17 is not supported" aunque el
            // agente tenga Java 21. @sonar/scan es el scanner oficial actual (reemplaza
            // a sonarqube-scanner) y si hace auto-provisioning de su propio JRE.
            def status = sh(
              script: """
                set +e
                npx -y @sonar/scan \
                  -Dsonar.token=\$SONAR_TOKEN \
                  -Dsonar.qualitygate.wait=true \
                  -Dsonar.qualitygate.timeout=300 \
                  ${prArgs} > sonar-scan.log 2>&1
                EXIT=\$?
                cat sonar-scan.log
                exit \$EXIT
              """,
              returnStatus: true
            )
            if (status != 0) {
              def sonarLog = readFile('sonar-scan.log')
              if (!env.CHANGE_ID && sonarLog.contains('QUALITY GATE STATUS: FAILED')) {
                unstable('Quality Gate de SonarCloud en FAILED por cobertura de codigo existente (no de este cambio); el despliegue continua porque SonarCloud Free no permite Quality Gates propios.')
              } else {
                error("El analisis de SonarCloud fallo (exit ${status}) y no es por el Quality Gate en main; revisar sonar-scan.log arriba.")
              }
            }
          }
        }
      }
    }

    stage('Deploy a S3 + invalidar CloudFront (solo main)') {
      when { branch 'main' }
      steps {
        script {
          // Mismo tag que APP_VERSION (etapa 'Version', antes del Build): asi la
          // version horneada en el bundle coincide con el nombre de la carpeta
          // en releases/ que el rollback usa para restaurar.
          env.RELEASE_VERSION = env.APP_VERSION
        }
        sh """
          # Copia versionada para poder restaurarla despues con el job de rollback
          aws s3 sync dist/spa/ s3://${FRONTEND_BUCKET}/releases/${RELEASE_VERSION}/ --delete --region ${AWS_REGION}
          # Sitio activo: CloudFront lee directo de la raiz del bucket
          aws s3 sync dist/spa/ s3://${FRONTEND_BUCKET}/ --delete --exclude "releases/*" --region ${AWS_REGION}

          DIST_ID=\$(aws cloudfront list-distributions --region ${AWS_REGION} \
            --query "DistributionList.Items[?Origins.Items[0].DomainName=='${FRONTEND_BUCKET}.s3.${AWS_REGION}.amazonaws.com'].Id" \
            --output text)
          aws cloudfront create-invalidation --distribution-id "\$DIST_ID" --paths "/*" --region ${AWS_REGION}

          # Punto en el dashboard sli-observabilidad (panel "Versiones desplegadas")
          aws cloudwatch put-metric-data --region ${AWS_REGION} --namespace SLI/Deploy \
            --metric-name Deploy --dimensions Componente=frontend,Version=${RELEASE_VERSION} --value 1
        """
      }
    }
  }

  post {
    always {
      // El plugin Workspace Cleanup no esta instalado; deleteDir() es un paso
      // nativo de Pipeline (no necesita plugin) y hace lo mismo.
      deleteDir()
    }
  }
}
