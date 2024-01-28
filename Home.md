# Port Scanner

## Overview

The Port Scanner is a tool used to scan a range of IP addresses and ports to determine which ports are open and accessible. It is commonly used by network administrators and security professionals to identify potential vulnerabilities and monitor network activity.

## Features

- **IP Range Scanning**: Scans a specified range of IP addresses to check for open ports.
- **Port Range Scanning**: Allows scanning of a range of ports on each IP address.
- **Multi-threaded Scanning**: Utilizes multi-threading to improve scanning speed and efficiency.
- **Customizable Options**: Provides options to customize scan parameters such as timeout, thread count, and output format.
- **Interactive and Scripted Modes**: Supports both interactive mode for manual scanning and scripted mode for automated scanning tasks.

## Installation

To install and use the Port Scanner, follow these steps:

1. **Clone the Repository**:
   ```
   git clone https://github.com/YousefAboElFoul/port-scanner.git
   ```

2. **Navigate to the Directory**:
   ```
   cd port-scanner
   ```

3. **Install Dependencies**:
   ```
   pip install -r requirements.txt
   ```

4. **Run the Scanner**:
   ```
   python port_scanner.py
   ```

## Usage

The Port Scanner provides various options for scanning IP addresses and ports. Here are some common usage examples:

- **Scan Single IP Address**:
  ```
  python port_scanner.py -t 192.168.1.1
  ```

- **Scan IP Range**:
  ```
  python port_scanner.py -t 192.168.1.1-192.168.1.10
  ```

- **Scan Specific Ports**:
  ```
  python port_scanner.py -t 192.168.1.1 -p 80,443
  ```

- **Scan All Ports (1-65535)**:
  ```
  python port_scanner.py -t 192.168.1.1 -p all
  ```

For more options and usage instructions, refer to the [Documentation](#documentation) section below.

## Documentation

For detailed documentation and usage instructions, please refer to the [Port Scanner Documentation](docs/README.md).

## Contributing

Contributions to the Port Scanner project are welcome! If you would like to contribute new features, improvements, or bug fixes, please fork the repository, make your changes, and submit a pull request.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## Acknowledgements

- Special thanks to TheCyberMentor for their inspiration and guidance in developing this Port Scanner.
