## Exceptions

```
SSCException                  # Basic custom error
├── CSVReaderException        # Error while reading file         
│   ├── DataInvalidFormat     # Error in data format from .csv file  
│   └── FileInvalidFormat     # Critical file reading error (wrong extension, etc.)
├── CheckerException          # More warning than error (no access to IP address, TCP or HTTPS ports closed, etc.)
└── InternetConnectionError   # Internet connection error
```
