# Third-Party Software Notices

Aetherium relies on various open-source and commercial libraries to provide its AI-powered UI automation capabilities. Below is a list of the software components used, their licenses, and links to their respective projects.

## Frameworks & Core Infrastructure
* **.NET 10.0 (Windows)**: Developed by Microsoft. [cite_start]Licensed under the [MIT License](https://github.com/dotnet/core/blob/main/LICENSE.TXT). [cite: 1, 4, 5]
* **.NET Reactor**: Version 7.5.0.0. Used for assembly protection and licensing. [cite_start]Licensed by [Eziriz](https://www.eziriz.com/). [cite: 6]

## AI & Integration Libraries
* **Microsoft.Extensions.AI / OpenAI**: Version 10.5.0. Used for AI orchestration. [cite_start]Licensed under the [MIT License](https://github.com/dotnet/extensions/blob/main/LICENSE.txt). [cite: 1]
* **GeminiDotnet.Extensions.AI**: Version 0.23.0. [cite_start]Licensed under the [MIT License](https://github.com/google-gemini/gemini-dotnet/blob/main/LICENSE). [cite: 1]

## Automation & Browser Tools
* **Selenium WebDriver**: Version 4.43.0. [cite_start]Licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). [cite: 1]
* **Microsoft Edge Driver**: Version 147.0.3912.60. [cite_start]Subject to the [Microsoft Software License Terms](https://developer.microsoft.com/en-us/microsoft-edge/tools/webdriver/). [cite: 1]
* **Microsoft WebView2**: Version 1.0.3912.50. [cite_start]Licensed under the [Microsoft Software License Terms](https://docs.microsoft.com/en-us/microsoft-edge/webview2/concepts/distribution). [cite: 1]

## Data & Logging
* **LiteDB**: Version 5.0.21. [cite_start]Licensed under the [MIT License](https://github.com/mbdavid/LiteDB/blob/master/LICENSE). [cite: 1]
* **Serilog & Sinks**: Includes Serilog (v4.3.1), Console (v6.1.1), File (v7.0.0), and TextWriter (v3.0.0). [cite_start]Licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). [cite: 1, 2, 4, 5]

---

## License Texts

### MIT License
*Used by: .NET, Microsoft.Extensions.AI, GeminiDotnet.Extensions.AI, LiteDB.*

> Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:
>
> The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.

### Apache License 2.0
*Used by: Selenium, Serilog.*

> Licensed under the Apache License, Version 2.0 (the "License"); you may not use this file except in compliance with the License. You may obtain a copy of the License at: http://www.apache.org/licenses/LICENSE-2.0
>
> Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the License for the specific language governing permissions and limitations under the License.

---
*Last Updated: April 2026*