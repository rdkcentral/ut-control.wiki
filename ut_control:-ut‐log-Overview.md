* **Purpose:** This header file provides a comprehensive logging mechanism. It offers various macros and functions to log messages at different levels (e.g., INFO, DEBUG, ERROR) with useful metadata like timestamps, file names, line numbers, and function names.
* **Colourized Output:** It leverages ANSI escape codes to colourize the output for better readability in the terminal.
* **Log File Management:** It includes functions to set the log file path and retrieve the active log file name.
* **Core Logging Functions:**  The primary functions are `UT_log` and `UT_logPrefix`, which handle the formatting and writing of log messages to the designated file.

**Example Usage**

```c
#include "ut_log.h" // Include the header file

void testFunction() 
{
    UT_LOG_STEP("Starting testFunction"); 

    // ... your test code ...

    int result = someCalculation();
    UT_LOG_DEBUG("Result of calculation: %d", result); 

    if (result != expectedValue) {
        UT_LOG_ERROR("Test failed: Unexpected result");
    }

    UT_LOG_STEP("Finishing testFunction");
}
```