# Spacewalk File Formats

Welcome to the official documentation for Spacewalk file formats. As Spacewalk evolves, we are transitioning from the legacy, text-based file format to a more efficient and scalable binary format based on HDF5.

## Overview

Spacewalk currently supports two primary file formats:

- **Spacewalk Binary File Format (.sw):**  
  Our new binary format, built on the robust HDF5 standard, is designed for high-performance data storage and retrieval. It offers faster read/write operations, improved scalability, and better support for complex, hierarchical datasets. This format is the future of Spacewalk data management.


- **Legacy Spacewalk Text Format (.swt):**  
  This text-based format was the original method for storing Spacewalk data. While it remains in use for some historical data, it is now deprecated. We encourage users to transition away from this format as it lacks the performance and scalability required for modern applications.

## Why Transition to the Binary Format?

- **Enhanced Performance:**  
  The binary format significantly reduces the time required for data processing, enabling faster operations and better overall application performance.

- **Scalability:**  
  Built to handle large and complex datasets, the binary format ensures that Spacewalk remains responsive and efficient as your data grows.

- **Future-Proofing:**  
  As new features and analytical tools are developed for Spacewalk, the binary format will serve as a more robust foundation for integration and innovation.

## Important Note on the Legacy Format

While some text-based (`.swt`) files are still in circulation, they are part of a legacy system that is being phased out. We strongly recommend migrating to the binary (`.sw`) format to take full advantage of the improvements and future enhancements planned for Spacewalk.

## Learn More

For detailed technical specifications and usage instructions, please refer to:
- [Legacy Spacewalk Text Format](Legacy-Spacewalk-Text-Format.md)
- [Spacewalk Binary File Format](Spacewalk-Binary-File-Format.md)

