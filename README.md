# Jenkins with Configuration as Code on Docker

This project sets up a complete Jenkins infrastructure using Docker Compose, featuring:

- **Jenkins Server**: Configured using Jenkins Configuration as Code (JCasC)
- **Jenkins Agent**: Docker-based build agent with GCC and build tools
- **Reproducible Configuration**: All configuration is stored as code

## Project Structure

```
jenkins-jcasc/
├── docker-compose.yml          # Main orchestration file
├── .env                        # Environment variables
├── jenkins-server/
│   ├── Dockerfile              # Jenkins server image
│   ├── jenkins-casc.yaml       # Jenkins Configuration as Code
│   └── plugins.txt             # Jenkins plugins to install
├── agent-gcc/
│   └── Dockerfile              # GCC build agent
├── agent-stm32/
│   └── Dockerfile              # STM32 build agent
└── README.md                   # This file
```

Sample repositories used in this configuration:
- [marcocastellari/cpp-hello-world](https://github.com/marcocastellari/cpp-hello-world.git)
- [marcocastellari/stm32-hello-world](https://github.com/marcocastellari/stm32-hello-world.git)

## Quick Start

### Prerequisites

- Docker and Docker Compose installed

### 1. Set Up Environment Variables

**IMPORTANT**: Configure passwords before starting!

```bash
# Copy the environment template
cp .env.example .env
```

**Change the default passwords** in `.env` before first use:
- `JENKINS_ADMIN_PASSWORD`
- `JENKINS_DEVELOPER_PASSWORD`  
- `JENKINS_VIEWER_PASSWORD`

**Configure GitHub Integration** (optional but recommended):
- `GITHUB_PAT` - Your GitHub Personal Access Token
- `GITHUB_USERNAME` - Your GitHub username

### 2. Start the Infrastructure

```bash
docker-compose up -d
```

This will:
- Build the Jenkins server with your plugins
- Build the build agent with GCC
- Start both services with your secure passwords
- Create persistent volumes for data

### 3. Access Jenkins

- **URL**: http://localhost:8080
- **Credentials**: Use the passwords you set in `.env`
  - Admin: `admin` / `[your JENKINS_ADMIN_PASSWORD]`
  - Developer: `developer` / `[your JENKINS_DEVELOPER_PASSWORD]`
  - Viewer: `viewer` / `[your JENKINS_VIEWER_PASSWORD]`

### 4. Connect the Agent

The agent should automatically connect to Jenkins. You can verify this in:
- Jenkins Dashboard → Manage Jenkins → Nodes

## Configuration

### Build Agents

The setup includes **two specialized build agents**:

#### **GCC Agent** (`agent-gcc`)
- **GCC/G++**: C/C++ compilation
- **Make & CMake**: Build systems
- **Python 3**: Scripting and tools
- **Node.js & NPM**: JavaScript/Node.js projects
- **Git**: Version control
- **Docker**: For containerized builds

#### **STM32 Agent** (`agent-stm32`)
- **ARM GNU Toolchain**: Complete ARM Cortex-M development
- **STM32 Tools**: STM32CubeProgrammer, OpenOCD, ST-Link
- **Embedded Tools**: PlatformIO, PyOCD, DFU utilities
- **Debug Tools**: GDB multiarch, minicom, picocom
- **Python/Node.js**: For automation and tooling
- **USB Device Access**: Direct STM32 programming support

## Sample Pipeline

A sample pipeline job is automatically created. You can also create new jobs using:

```groovy
pipeline {
    agent {
        label 'docker'
    }
    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/your-org/your-repo.git'
            }
        }
        stage('Build') {
            steps {
                sh '''
                    gcc -o hello hello.c
                    ./hello
                '''
            }
        }
        stage('Test') {
            steps {
                sh 'make test'
            }
        }
    }
}
```

## Management Commands

### Start the infrastructure
```bash
docker-compose up -d
```

### Stop the infrastructure
```bash
docker-compose down
```

### Stop and remove volumes (This deletes all data)
```bash
docker-compose down -v
```

### Rebuild images
```bash
docker-compose build --no-cache
docker-compose up -d
```

## Customization

### Adding Plugins

Edit `jenkins-server/plugins.txt` and add plugin IDs:
```
your-plugin-id:version
```

### Modifying Configuration

Edit `jenkins-casc.yaml` to change:
- User accounts and permissions
- Tool configurations
- System settings
- Job DSL scripts
