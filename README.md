# Pond Mobile CDR Tools

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)

A comprehensive toolkit for processing Call Detail Records (CDRs). This package provides tools for synchronization and managing CDR files.

## Features

- **CDR Synchronization**: Automated sync of CDR files from various sources
- **Alert System**: Email and messenger notifications for CDR-related events
- **File Management**: Rule-based copying and organization of CDR files

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For support, contact support@pondmobile.com

## Adding a new customer ABC:

1) Create a file structure for the customer
  - /CDR/custom/ABC

2) Create a cdr_copy job for the customer:
  - copy task.env.example to the ABC.env in the /PondCDRSuite/cdr_copy/config directory

3) Create a cdr_sync job for the customer:
  - copy client_example.env.example to the ABC.env in the /PondCDRSuite/cdr_sync/config directory

4) Create a cronjob for the pipeline in the /etc/cron.d/ folder 


