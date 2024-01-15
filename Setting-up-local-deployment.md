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