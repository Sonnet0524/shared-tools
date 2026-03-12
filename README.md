# Shared Tools - 文件阅读工具

> 所有Agent项目共享的文件阅读理解工具

---

## 支持的文件格式

| 格式 | 说明 | 工具函数 |
|------|------|----------|
| `.xlsx` | Excel 2007+ | `read_xlsx` |
| `.xlsm` | Excel 2007+ (带宏) | `read_xlsx` |
| `.xls` | Excel 97-2003 | `read_xls` |
| `.et` | WPS 表格 | `read_et` |
| `.docx` | Word 文档 | `read_docx` |

## 使用方法

### 1. 安装依赖

```bash
pip install -r requirements.txt
```

### 2. 在项目中引用

**方式A：添加到 PYTHONPATH**

```bash
# Windows
set PYTHONPATH=%PYTHONPATH%;D:\opencode\github\shared-tools

# Linux/Mac
export PYTHONPATH=$PYTHONPATH:/path/to/shared-tools
```

**方式B：在代码中添加路径**

```python
import sys
sys.path.insert(0, r'D:\opencode\github\shared-tools')

from read_excel import read_excel, read_excel_as_markdown
from read_docx import read_docx, read_docx_as_markdown
```

### 3. API 示例

#### Excel 文件读取

```python
from read_excel import read_excel, read_excel_as_markdown

# 读取为结构化数据
data = read_excel('data.xlsx')
print(data['file_info'])
print(data['sheets'][0]['data'])

# 读取为 Markdown
md = read_excel_as_markdown('data.xlsx')
print(md)

# 指定工作表和最大行数
data = read_excel('data.xlsx', sheet_names=['Sheet1'], max_rows=100)
```

#### Word 文档读取

```python
from read_docx import read_docx, read_docx_as_markdown

# 读取为结构化数据
data = read_docx('document.docx')
print(data['title'])
print(data['content'])

# 读取为 Markdown
md = read_docx_as_markdown('document.docx')
print(md)
```

## 返回数据结构

### Excel 返回结构

```python
{
    "file_info": {
        "file_path": "文件路径",
        "total_sheets": 工作表总数,
        "read_sheets": 实际读取数量,
        "format": ".xlsx"
    },
    "sheets": [
        {
            "name": "工作表名称",
            "rows": 行数,
            "columns": 列数,
            "data": [[单元格数据...], ...]
        }
    ]
}
```

### Word 返回结构

```python
{
    "file_info": {
        "file_path": "文件路径",
        "paragraphs_count": 段落数,
        "tables_count": 表格数
    },
    "title": "文档标题",
    "content": [
        {"type": "heading", "level": 1, "text": "标题文本"},
        {"type": "paragraph", "text": "段落文本"},
        {"type": "list", "text": "列表项"}
    ],
    "tables": [
        {"rows": 3, "columns": 2, "data": [[...], [...]]}
    ]
}
```

## Agent 项目使用

各Agent项目可在 `AGENTS.md` 或技能文档中引用此工具：

```markdown
## 文件阅读能力

使用共享工具 `shared-tools/` 读取各类文件：

- Excel 文件：`read_excel()`, `read_excel_as_markdown()`
- Word 文件：`read_docx()`, `read_docx_as_markdown()`

工具位置：`D:\opencode\github\shared-tools`
```

---

**维护者**: Shared Tools  
**更新时间**: 2026-03-09  
**版本**: 1.1.0

---

## 📝 许可

[![License: AGPL v3](https://img.shields.io/badge/License-AGPL%20v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)

本项目采用 GNU Affero General Public License v3.0 (AGPL v3.0) 协议开源。
