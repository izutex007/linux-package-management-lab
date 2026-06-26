Notes – Linux Package Management Lab
Date

June 26, 2026

Lab Objective

The objective of this lab was to understand how software is managed on Ubuntu Linux using the Advanced Package Tool (APT). I learned how packages are installed, updated, searched for, and removed from the system.

Key Concepts Learned
1. Software Packages

A software package is a bundled application that contains the program, configuration files, documentation, and other files required for installation.

Examples:

Nginx
Git
Docker
Python
2. Package Manager

Ubuntu uses APT (Advanced Package Tool) to manage software packages.

APT allows users to:

Install software
Update package information
Upgrade installed packages
Remove software
Search for available packages
3. Package Repositories

Repositories are online servers that store thousands of software packages.

When running:

sudo apt update

Ubuntu contacts these repositories to download the latest package information.

4. Dependencies

Many applications rely on additional software called dependencies.

APT automatically downloads and installs required dependencies during installation.

Example:

Installing Nginx also installs any libraries or supporting packages it requires.

Commands Practiced
Refresh package information
sudo apt update

Downloads the latest list of available software packages from Ubuntu repositories.

Upgrade installed software
sudo apt upgrade

Updates installed packages to their newest available versions.

Search for packages
apt search nginx

Searches Ubuntu repositories for packages related to Nginx.

Install software
sudo apt install nginx

Installs the Nginx web server together with any required dependencies.

Remove software
sudo apt remove nginx

Removes the Nginx package while leaving configuration files.

View installed packages
apt list --installed

Displays all software currently installed on the system.

Observations
Updating package information does not install updates.
Installing software usually requires administrator (sudo) privileges.
APT automatically resolves dependencies.
Ubuntu repositories contain thousands of packages.
Removing a package does not always remove its configuration files.
Challenges Encountered
Understanding the difference between update and upgrade.
Learning when administrator privileges are required.
Becoming familiar with the structure of Linux package management commands.
Key Takeaways
Package management is a fundamental Linux administration skill.
APT simplifies software installation and maintenance.
Keeping package information updated is essential before installing software.
Linux package management is more centralized than downloading installers manually on Windows.
Next Topics to Learn
Difference between apt remove and apt purge
Cleaning unused dependencies with:
sudo apt autoremove
Viewing package details:
apt show <package-name>
Checking where installed programs are located:
which <command>
Understanding package files with dpkg
Summary

This lab introduced the basics of package management in Ubuntu Linux. I learned how to interact with software repositories, install and remove applications, update the system, and understand how dependencies are handled automatically. These skills form an essential foundation for Linux administration and DevOps.