Welcome to the "Setting Up Local Deployment" section for the FEGA-Norway project. This guide is designed to streamline your setup process, making it as efficient and user-friendly as possible. Suitable for both experienced developers and those new to the project, we'll guide you through each step to ensure your local deployment is ready for action.

# Prerequisites

To get started, ensure you have the following installed:

1. Java 21: The core programming language for the project.
1. Go 1.21: Required for specific GoLang modules.
1. Docker: Essential for creating isolated environments and running services.

# Recommended Tools

While not mandatory, these tools can enhance your development experience:

1. Gradle CLI: For handling compilation and build processes.
1. IntelliJ IDE: Popular among Java developers, it streamlines many aspects of Java development. However, alternatives like VSCode, emacs, or NeoVim are also compatible and can be equally effective.

The use of IntelliJ IDE is a preference, not a necessity. It's known for easing typical Java development challenges and can potentially accelerate your workflow. But rest assured, regardless of your IDE choice, the Gradle build tool will manage all compilation, building, and testing, ensuring a smooth contribution process for everyone.

## Java
There are several ways to install Java based on your operating system. This guide will go over Linux, MacOS and Windows setups.

### Linux
While most of development has been done and tested using the Temurin variant of the JDK, others variant fron different vendors should work identically. The install instructions for the temurin version can be found  [here](https://adoptium.net/installation/linux/)

### MacOS
For apple computers most vendor provide installers which you can simply download and run. Alternatively, you may also choose to install via package manager such as Homebrew or MacPorts.

For installing through Homebrew one simply needs to execute the following command to obtain the latest JDK.
```Bash
brew install --cask temurin
```

### Windows
Like MacOS most vendors also provide installers for their JDK.

Alternatively, if you wish to use Windows subsystems for Linux (WSL), simply follow the instructions for linux.

**NB!** There are multiple tools available if you wish to have multiple versions of Java or other tools and runtimes such as [asdf](https://asdf-vm.com/) and [SDKMan!](https://sdkman.io/). The instructions on installing and using them can be found in their respective documentations.

## Go

For installing go, the simplest solution is to follow the exact guide provided on the [Go website](https://go.dev/learn/) itself, regardless of the Operating system.

## Docker
While building the mono-repo doesn't require docker. Orchestration of the various microservices depends on docker and specifically `docker-compose`.
The detailed guides on how to setup docker for your specific operating system and architecture can be found [here](https://docs.docker.com/get-docker/)