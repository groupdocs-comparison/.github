# Document Comparison API & SDKs

[![Product Page](https://img.shields.io/badge/Product%20Page-2865E0?style=for-the-badge&logo=appveyor&logoColor=white)](https://products.groupdocs.com/comparison/) 
[![Docs](https://img.shields.io/badge/Docs-2865E0?style=for-the-badge&logo=Hugo&logoColor=white)](https://docs.groupdocs.com/comparison/) 
[![Demos](https://img.shields.io/badge/Demos-2865E0?style=for-the-badge&logo=appveyor&logoColor=white)](https://products.groupdocs.app/comparison/family) 
[![API](https://img.shields.io/badge/API-2865E0?style=for-the-badge&logo=html5&logoColor=white)](https://reference.groupdocs.com/comparison/) 
[![Blog](https://img.shields.io/badge/Blog-2865E0?style=for-the-badge&logo=WordPress&logoColor=white)](https://blog.groupdocs.com/category/comparison/) 
[![Search](https://img.shields.io/badge/Search-2865E0?style=for-the-badge&logo=searchengin&logoColor=white)](https://search.groupdocs.com/) 
[![Support](https://img.shields.io/badge/Support-2865E0?style=for-the-badge&logo=Discourse&logoColor=white)](https://forum.groupdocs.com/c/comparison) 
[![Temp License](https://img.shields.io/badge/Temp%20License-2865E0?style=for-the-badge&logo=rocket&logoColor=white)](https://purchase.groupdocs.com/temporary-license)

**GroupDocs.Comparison** is an enterprise-grade document comparison solution. It allows developers to seamlessly integrate document diffing capabilities into their own applications to detect changes in text, formatting, and document structure across **50+ file formats**.

## 📰 Latest Comparison News & Updates
* **Python via .NET 26.12.0** ([PyPI](https://pypi.org/project/groupdocs-comparison-net/26.12.0/)): OCR comparison of scanned images, spreadsheet changes that name their cell, the 26.10 engine on .NET 10, and the `groupdocs-comparison` command. [Release notes](https://releases.groupdocs.com/comparison/python-net/release-notes/2026/groupdocs-comparison-for-python-via-net-26-12-release-notes/)
* **.NET 26.10.0** ([NuGet](https://www.nuget.org/packages/GroupDocs.Comparison/26.10.0)): images compared by the text recognized in them (OCR), highlight colors for changed spreadsheet cells, and XLSX comparison in seconds instead of minutes. [Release notes](https://releases.groupdocs.com/comparison/net/release-notes/2026/groupdocs-comparison-for-net-26-10-release-notes/)
* **Java 26.11** ([GroupDocs repository](https://releases.groupdocs.com/java/repo/com/groupdocs/groupdocs-comparison/26.11/)): OCR comparison, spreadsheet rows matched by content, and PDF results laid out from the source page. [Release notes](https://releases.groupdocs.com/comparison/java/release-notes/2026/groupdocs-comparison-for-java-26-11-release-notes/)
* **Node.js via Java 26.11.0** ([npm](https://www.npmjs.com/package/@groupdocs/groupdocs.comparison)): the Java 26.11 engine, with the OCR options exported from the package root. [Release notes](https://releases.groupdocs.com/comparison/nodejs-java/release-notes/2026/groupdocs-comparison-for-node-js-via-java-26-11-release-notes/)
* **MCP server 26.12.1** ([NuGet](https://www.nuget.org/packages/GroupDocs.Comparison.Mcp)): compare documents from Claude, Cursor or Copilot, locally.

## 📂 Supported Platforms & Repository Groups

### 🌐 .NET Document Comparison (C#, ASP.NET, WinForms)
High-performance APIs for the .NET framework and .NET Core.
* **[GroupDocs.Comparison-for-.NET](https://github.com/groupdocs-comparison/GroupDocs.Comparison-for-.NET)**: Core engine for C# and VB.NET.
* **[GroupDocs.Comparison-for-.NET-MVC](https://github.com/groupdocs-comparison/GroupDocs.Comparison-for-.NET-MVC)**: Web-based comparison UI for ASP.NET MVC.

```bash
dotnet add package GroupDocs.Comparison
```

```csharp
using GroupDocs.Comparison;

// Load the source document
using (Comparer comparer = new Comparer("source.docx"))
{
    // Add the document to compare it with
    comparer.Add("target.docx");

    // Save the result with the changes marked
    comparer.Compare("result.docx");
}
```

### ☕ Java Document Comparison (Maven, Spring)
Native Java libraries for cross-platform document processing.
* **[GroupDocs.Comparison-for-Java](https://github.com/groupdocs-comparison/GroupDocs.Comparison-for-Java)**: Standard Java API for file diffing.
* **[GroupDocs.Comparison-for-Java-Spring](https://github.com/groupdocs-comparison/GroupDocs.Comparison-for-Java-Spring)**: Document comparison for Spring Boot.

Add the GroupDocs repository (`https://releases.groupdocs.com/java/repo/`) and the dependency `com.groupdocs:groupdocs-comparison:26.11`.

```java
import com.groupdocs.comparison.Comparer;

// Load the source document
try (Comparer comparer = new Comparer("source.docx")) {
    // Add the document to compare it with
    comparer.add("target.docx");

    // Save the result with the changes marked
    comparer.compare("result.docx");
}
```

### 🟩 Node.js Document Comparison (Node.js via Java)
Fast Node.js integration that wraps the Java engine for cross-platform diffing.
* **[GroupDocs.Comparison-for-Node.js-via-Java](https://github.com/groupdocs-comparison/GroupDocs.Comparison-for-Node.js-via-Java)**: Runnable samples for comparing Word, PDF, Excel, images, and more from Node.js.

```bash
npm install @groupdocs/groupdocs.comparison
```

```javascript
const groupdocs = require('@groupdocs/groupdocs.comparison');

// Load the source document
const comparer = new groupdocs.Comparer('source.docx');

// Add the document to compare it with
comparer.add('target.docx');

// Save the result with the changes marked
comparer.compare('result.docx');
comparer.close();
```

### 🐍 Python Document Comparison (Python via .NET)
Python 3.5 to 3.14 on Windows, Linux and macOS; the wheel embeds the .NET runtime, so nothing else needs installing.
* **[GroupDocs.Comparison-for-Python-via-.NET](https://github.com/groupdocs-comparison/GroupDocs.Comparison-for-Python-via-.NET)**: Runnable examples for every page of the Python documentation.
* [PyPI](https://pypi.org/project/groupdocs-comparison-net/) · [Documentation](https://docs.groupdocs.com/comparison/python-net/) · [API reference](https://reference.groupdocs.com/comparison/python-net/) · [Releases](https://releases.groupdocs.com/comparison/python-net/)

```bash
pip install groupdocs-comparison-net
```

```python
from groupdocs.comparison import Comparer

def compare_word_documents():
    # Load the source document
    with Comparer("source.docx") as comparer:

        # Add the document to compare it with
        comparer.add("target.docx")

        # Save the result with the changes marked
        comparer.compare("result.docx")

if __name__ == "__main__":
    compare_word_documents()
```

### MCP Server for AI Agents (Claude, Cursor, Copilot)
Let AI agents compare PDF, Word, Excel, PowerPoint and text documents and produce diff reports through the GroupDocs engine — **locally over MCP**; no uploads, no cloud, works in evaluation mode out of the box and with your existing license.
* **[GroupDocs.Comparison.Mcp](https://github.com/groupdocs-comparison/GroupDocs.Comparison.Mcp)**: The MCP server (MIT) — one-click IDE install buttons, Docker image, NuGet tool.
* **[GroupDocs.Mcp.Installer](https://github.com/groupdocs/GroupDocs.Mcp.Installer)**: Cross-platform installer — wizard, per-client registration (Claude Desktop, Claude Code, VS Code, VS 2022, Cursor, Windsurf, Cline, Codex), and post-install verification.
* **[GroupDocs.Comparison.Mcp.Tests](https://github.com/groupdocs-comparison/GroupDocs.Comparison.Mcp.Tests)**: Integration suite that verifies every published release on Linux/macOS/Windows.

```bash
# Install and run in one command (.NET 10), then just ask your agent:
dnx GroupDocs.Comparison.Mcp --yes
```

> "Compare contract-v1.docx with contract-v2.docx and list every change."
> "Mark up the differences between the two versions of the price list."

🌐 [Product page](https://products.groupdocs.com/comparison/mcp/) · 📘 [MCP documentation](https://docs.groupdocs.com/comparison/mcp/) · 📦 [NuGet](https://www.nuget.org/packages/GroupDocs.Comparison.Mcp) · 🐳 [Docker](https://github.com/orgs/groupdocs-comparison/packages/container/package/comparison-net-mcp) · [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.groupdocs-comparison/groupdocs-comparison-mcp) · [All GroupDocs MCP servers](https://docs.groupdocs.com/total/mcp/servers/)

---

## ✅ API Key Features & Benefits
* **Multi-Document Comparison:** Compare more than two files simultaneously to track version history.
* **Detailed Format Support:** Diff PDF, Word (DOCX), Excel (XLSX), PowerPoint (PPTX), and many more.
* **Style & Formatting Detection:** Identify changes in font types, sizes, and styles, not just plain text.
* **Change Management:** Programmatically accept or reject individual detected changes.
* **Metadata Processing:** Preserve or customize metadata in result documents.

## 🆘 Technical Support & Resources
* **Documentation:** Comprehensive [Guides and Tutorials](https://docs.groupdocs.com/comparison/).
* **Support:** Expert help at the [GroupDocs Free Support Forum](https://forum.groupdocs.com/c/comparison).
* **Evaluation:** Download a [Temporary License](https://purchase.groupdocs.com/temporary-license) for full feature testing.