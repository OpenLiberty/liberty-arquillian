pipeline {
    agent none

    options {
        timeout(time: 120, unit: 'MINUTES')
        disableConcurrentBuilds()
    }

    stages {
        stage('PR Verification') {
            matrix {
                axes {
                    axis {
                        name 'JAVA_VERSION'
                        values '11', '25'
                    }
                    axis {
                        name 'RUNTIME'
                        values 'ol', 'wlp-ee9', 'wlp-ee10', 'wlp-ee11'
                    }
                    axis {
                        name 'PLATFORM'
                        values 'linux', 'windows'
                    }
                }
                when {
                    beforeAgent true
                    expression {
                        return shouldRun(env.PLATFORM, env.JAVA_VERSION, env.RUNTIME)
                    }
                }
                agent {
                    // The Linux exclusion keeps Linux cells off the Windows agent
                    label "${env.PLATFORM == 'windows' ? 'common-components-windows' : '!common-components-windows'}"
                }
                environment {
                    LT_ARTIFACTORY_USERNAME = credentials('wasdev.artifactory.username')
                    LT_ARTIFACTORY_PASSWORD = credentials('wasdev.artifactory.password')
                }
                stages {
                    stage('Checkout liberty-arquillian') {
                        steps {
                            checkout scm
                        }
                    }
                    stage('Build and Test') {
                        steps {
                            script {
                                if (env.PLATFORM == 'windows') {
                                    // The tests start Liberty servers (defaultServer, restServer, ...) with fixed
                                    // names and ports, and the container refuses to start if a server with the same
                                    // name is already running. Matrix cells share the Windows agent, so run them
                                    // one at a time per agent.
                                    lock(resource: "liberty-arquillian-${env.NODE_NAME}") {
                                        performBuild(env.PLATFORM, env.JAVA_VERSION, env.RUNTIME)
                                    }
                                } else {
                                    performBuild(env.PLATFORM, env.JAVA_VERSION, env.RUNTIME)
                                }
                            }
                        }
                    }
                }
                post {
                    always {
                        script {
                            performPost(env.PLATFORM, env.JAVA_VERSION, env.RUNTIME)
                        }
                    }
                }
            }
        }
    }
}

// --- Helper Functions to prevent Jenkins "Method too large" error ---

def shouldRun(platform, javaVersion, runtime) {
    // Exclusion checks matching .github/workflows/maven.yml
    if (javaVersion == '25' && runtime == 'wlp-ee9') {
        return false
    }
    if (javaVersion == '21' && runtime == 'wlp-ee9') {
        return false
    }
    if (javaVersion == '11' && runtime == 'wlp-ee11') {
        return false
    }
    return true
}

def performBuild(platform, javaVersion, runtime) {
    def cell = "${platform} / Java ${javaVersion} / ${runtime}"
    def jdkTool = platform == 'linux'
        ? "jdk${javaVersion}"
        : "windows-jdk${javaVersion}"

    def jdkRoot = tool name: jdkTool, type: 'jdk'
    def jdkHome = findJdkHome(cell, jdkRoot)
    def binSep = isUnix() ? '/' : '\\'

    // Read runtimeVersion from config file
    def ciConfig = readYaml(file: 'jenkins/ci-config.yaml')
    def runtimeVersion = ciConfig.runtimeVersion ?: "26.0.0.6"

    withEnv([
        "JAVA_HOME=${jdkHome}",
        "PATH+JDK=${jdkHome}${binSep}bin",
        // Matrix cells run concurrently on the same Windows agent; a shared ~/.m2 causes
        // file-lock errors (*.lastUpdated), so use a per-workspace local repository.
        "MAVEN_REPO_LOCAL=${env.WORKSPACE}${binSep}.m2${binSep}repository"
    ]) {
        runShell("[${cell}] java -version", 'java -version')
        withArtifactory {
            if (isUnix()) {
                sh(
                    label: "[${cell}] Build with Maven",
                    script: "mvn -V clean verify -s \"\$LT_ARTIFACTORY_SETTINGS_FILE\" -ntp \"-Dliberty.runtime=${runtime}\" \"-DruntimeVersion=${runtimeVersion}\""
                )
            } else {
                bat(
                    label: "[${cell}] Build with Maven",
                    script: "mvn -V clean verify -s \"%LT_ARTIFACTORY_SETTINGS_FILE%\" -ntp \"-Dmaven.repo.local=%MAVEN_REPO_LOCAL%\" \"-Dliberty.runtime=${runtime}\" \"-DruntimeVersion=${runtimeVersion}\""
                )
            }
        }
    }
}

def performPost(platform, javaVersion, runtime) {
    if (isUnix()) {
        sh "find . -name 'TEST-*.xml' -path '*/surefire-reports/*' | while read f; do mv \"\$f\" \"\${f%.xml}-${platform}-java${javaVersion}-runtime${runtime}.xml\"; done || true"
    } else {
        // Renaming in place fails on Windows: the surefire report paths are close to the 260 char
        // MAX_PATH limit. Copy each report into a short top-level folder under the suffixed name instead.
        bat """
            if exist test-reports rmdir /s /q test-reports
            mkdir test-reports
            for /f "delims=" %%f in ('dir /s /b TEST-*.xml ^| findstr /i surefire-reports') do copy /y "%%f" "test-reports\\%%~nf-${platform}-java${javaVersion}-runtime${runtime}.xml"
        """
    }
    junit(
        allowEmptyResults: true,
        testResults: isUnix()
            ? "**/surefire-reports/TEST-*-${platform}-java${javaVersion}-runtime${runtime}.xml"
            : "test-reports/TEST-*-${platform}-java${javaVersion}-runtime${runtime}.xml",
        checksName: "${platform} / Java ${javaVersion} / ${runtime}"
    )
}

// Runs a command with the shell of the agent OS (sh on Linux, bat on Windows).
def runShell(String label, String script) {
    if (isUnix()) {
        sh(label: label, script: script)
    } else {
        bat(label: label, script: script)
    }
}

// Returns the directory containing bin/java (or bin\java.exe) below the JDK tool root. The JDK
// archives can unpack into a versioned subfolder, so the tool root itself is not always JAVA_HOME.
// Falls back to the tool root when nothing is found.
def findJdkHome(String cell, String jdkRoot) {
    def found
    if (isUnix()) {
        found = sh(
            label: "[${cell}] Locate JDK home",
            script: "find ${jdkRoot} -maxdepth 2 -name 'java' -path '*/bin/java' | head -1 | sed 's|/bin/java||'",
            returnStdout: true
        ).trim()
    } else {
        found = bat(
            label: "[${cell}] Locate JDK home",
            script: "@powershell -NoProfile -Command \"Get-ChildItem -Path '${jdkRoot}' -Recurse -Depth 2 -Filter java.exe | Where-Object { \$_.Directory.Name -eq 'bin' } | Select-Object -First 1 | ForEach-Object { \$_.Directory.Parent.FullName }\"",
            returnStdout: true
        ).trim()
    }
    return found ?: jdkRoot
}

// Runs the body with the Liberty Tools Artifactory mirror settings.xml available as
// LT_ARTIFACTORY_SETTINGS_FILE (credentials come from the matrix environment block).
def withArtifactory(Closure body) {
    configFileProvider([
        configFile(fileId: 'liberty.tools.artifactory.settings.xml', variable: 'LT_ARTIFACTORY_SETTINGS_FILE')
    ]) {
        body()
    }
}
