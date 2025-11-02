[简体中文](README_CN.md)

# Borderlands 4 Python De & Reserializer

This project is a Python port of the original Go-based [borderlands4-serials](https://github.com/Nicnl/borderlands4-serials/tree/master) by Nicnl. It provides tools to convert Borderlands 4 savegame serials from Base85 to a human-readable format and back.

## Usage

The `main.py` script serves as a demonstration of the library's capabilities. You can use the underlying functions as an API to perform conversions:

-   **Base85 to Human-Readable Serial**: Decode a Base85 string into its structured, human-readable equivalent.
-   **Human-Readable Serial to Base85**: Serialize the structured data back into a Base85 string.

## License

This project is licensed under the AGPL-3.0 License.

## Acknowledgements

A special thank you to **@Nicnl** and **@InflamedSebi** for their original work and effort, which made this project possible.
