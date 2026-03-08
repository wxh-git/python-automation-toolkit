# 🐍 Python Automation Toolkit

**Version:** 1.0.0  
**Author:** wxh  
**License:** MIT  
**Language:** Python 3.8+

---

## 📖 项目介绍

Python 自动化脚本工具箱，专注于提升办公效率和数据处理能力。本工具集包含批量文件重命名、CSV/Excel 数据处理、文件整理等实用工具，帮助开发者和管理员自动化日常重复性任务。

### ✨ 核心特性

- 🚀 **批量文件重命名** - 支持前缀/日期/正则表达式等多种模式
- 📊 **数据处理工具** - CSV/Excel 读取、合并、转换、统计分析
- 📁 **效率工具集** - 文件分类整理、批量压缩、哈希计算等
- 🔧 **模块化设计** - 每个工具独立可用，也可组合使用
- 📝 **详细注释** - 代码清晰易懂，方便二次开发

---

## 🛠️ 技术栈

- **Python:** 3.8+
- **核心库:** pandas, openpyxl
- **标准库:** os, pathlib, csv, json, hashlib, zipfile, re, argparse

---

## 📦 安装说明

### 方法一：克隆仓库

```bash
# 克隆仓库
git clone https://github.com/wxh/python-automation-toolkit.git
cd python-automation-toolkit

# 安装依赖
pip install -r requirements.txt
```

### 方法二：直接下载

```bash
# 下载单个脚本
wget https://raw.githubusercontent.com/wxh/python-automation-toolkit/main/scripts/batch_renamer.py

# 运行脚本
python batch_renamer.py --help
```

---

## 📁 项目结构

```
python-automation-toolkit/
├── README.md                 # 项目说明文档
├── requirements.txt          # Python 依赖
├── LICENSE                   # MIT 许可证
├── scripts/                  # 核心脚本目录
│   ├── batch_renamer.py     # 批量重命名工具
│   ├── data_processor.py    # 数据处理工具
│   └── efficiency_tools.py  # 效率工具集
├── examples/                 # 使用示例
│   ├── rename_example.py
│   ├── data_merge_example.py
│   └── organize_files_example.py
└── tests/                    # 单元测试
    └── test_data_processor.py
```

---

## 🚀 快速开始

### 1. 批量文件重命名

```python
from scripts.batch_renamer import BatchRenamer

# 初始化工具
renamer = BatchRenamer('./photos')

# 列出所有 JPG 文件
files = renamer.list_files('*.jpg')
print(f'找到 {len(files)} 个文件')

# 使用日期前缀重命名
renamed = renamer.rename_with_date(files, date_format='%Y%m%d')
print(f'重命名了 {len(renamed)} 个文件')

# 查看重命名记录
for old, new in renamed:
    print(f'{old} -> {new}')
```

**命令行模式：**
```bash
# 使用日期前缀重命名
python scripts/batch_renamer.py ./photos --pattern "*.jpg" --mode date

# 使用自定义前缀
python scripts/batch_renamer.py ./docs --pattern "*.pdf" --mode prefix --prefix "DOC_"

# 预览模式（不实际重命名）
python scripts/batch_renamer.py ./photos --pattern "*.png" --mode prefix --prefix "IMG_" --dry-run
```

### 2. CSV/Excel 数据处理

```python
from scripts.data_processor import DataProcessor

processor = DataProcessor()

# 读取 CSV 文件
data = processor.read_csv('sales_q1.csv')
print(f'读取了 {len(data)} 行数据')

# 读取 Excel 文件
excel_data = processor.read_excel('sales_q2.xlsx', sheet_name='Sheet1')

# 合并数据
merged = processor.merge_data([data, excel_data])

# 数据筛选
filtered = processor.filter_data(merged, {'region': 'East'})

# 数据统计
stats = processor.calculate_stats(merged, column='amount')
print(f'总计：{stats["sum"]}, 平均：{stats["mean"]}')

# 导出结果
processor.write_csv('sales_full.csv', merged)
processor.write_excel('sales_report.xlsx', merged)
```

**命令行模式：**
```bash
# 合并多个 CSV 文件
python scripts/data_processor.py merge input1.csv input2.csv -o merged.csv

# CSV 转 Excel
python scripts/data_processor.py convert input.csv -o output.xlsx

# 数据统计
python scripts/data_processor.py stats sales.csv --column amount
```

### 3. 文件分类整理

```python
from scripts.efficiency_tools import EfficiencyTools

tools = EfficiencyTools()

# 按文件扩展名整理
organized = tools.organize_files_by_extension('./downloads')
print(f'整理了 {len(organized)} 个文件')

# 批量压缩文件
tools.batch_compress(['file1.txt', 'file2.txt'], output='archive.zip')

# 计算文件哈希
hash_value = tools.calculate_hash('important_file.pdf', algorithm='sha256')
print(f'SHA256: {hash_value}')

# 清理临时文件
deleted = tools.cleanup_temp_files('./temp', days_old=7)
print(f'删除了 {deleted} 个旧文件')
```

**命令行模式：**
```bash
# 整理下载文件夹
python scripts/efficiency_tools.py organize ~/Downloads

# 批量压缩
python scripts/efficiency_tools.py compress file1.txt file2.txt -o archive.zip

# 计算哈希
python scripts/efficiency_tools.py hash myfile.pdf --algorithm sha256
```

---

## 📚 API 文档

### BatchRenamer 类

```python
class BatchRenamer:
    """批量文件重命名工具"""
    
    def __init__(self, directory: str)
        """初始化工具，指定目标目录"""
    
    def list_files(self, pattern: str = "*", recursive: bool = False) -> List[Path]
        """列出匹配的文件"""
    
    def rename_with_prefix(self, files: List[Path], prefix: str, 
                          start_num: int = 1, padding: int = 3) -> List[Tuple[str, str]]
        """使用前缀和序号重命名"""
    
    def rename_with_date(self, files: List[Path], 
                        date_format: str = "%Y%m%d") -> List[Tuple[str, str]]
        """使用日期前缀重命名（基于文件修改时间）"""
    
    def rename_with_regex(self, files: List[Path], pattern: str, 
                         replacement: str) -> List[Tuple[str, str]]
        """使用正则表达式重命名"""
```

### DataProcessor 类

```python
class DataProcessor:
    """数据处理工具"""
    
    def read_csv(self, file_path: str, encoding: str = 'utf-8-sig', 
                delimiter: str = ',') -> List[Dict]
        """读取 CSV 文件"""
    
    def read_excel(self, file_path: str, sheet_name: Union[str, int] = 0) -> List[Dict]
        """读取 Excel 文件"""
    
    def write_csv(self, output_path: str, data: List[Dict], 
                 encoding: str = 'utf-8-sig')
        """写入 CSV 文件"""
    
    def write_excel(self, output_path: str, data: List[Dict], 
                   sheet_name: str = 'Sheet1')
        """写入 Excel 文件"""
    
    def merge_data(self, data_list: List[List[Dict]], 
                  how: str = 'outer') -> List[Dict]
        """合并多个数据集"""
    
    def filter_data(self, data: List[Dict], 
                   conditions: Dict) -> List[Dict]
        """筛选数据"""
    
    def calculate_stats(self, data: List[Dict], column: str) -> Dict
        """计算统计数据"""
```

### EfficiencyTools 类

```python
class EfficiencyTools:
    """效率工具集"""
    
    @staticmethod
    def organize_files_by_extension(directory: str, 
                                   dry_run: bool = False) -> List[Tuple[str, str]]
        """按扩展名整理文件"""
    
    @staticmethod
    def batch_compress(files: List[str], output: str, 
                      compression: int = zipfile.ZIP_DEFLATED)
        """批量压缩文件"""
    
    @staticmethod
    def calculate_hash(file_path: str, algorithm: str = 'md5') -> str
        """计算文件哈希值"""
    
    @staticmethod
    def cleanup_temp_files(directory: str, days_old: int = 7) -> int
        """清理临时文件"""
```

---

## 🧪 运行测试

```bash
# 安装测试依赖
pip install pytest

# 运行所有测试
pytest tests/

# 运行特定测试
pytest tests/test_data_processor.py -v

# 生成覆盖率报告
pytest --cov=scripts tests/
```

---

## 🤝 贡献指南

欢迎贡献代码！请遵循以下步骤：

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

---

## 📄 许可证

本项目采用 MIT 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情。

---

## 📞 联系方式

- **Author:** wxh
- **GitHub:** [@wxh](https://github.com/wxh)
- **Email:** wxh@example.com

---

## 🙏 致谢

感谢所有贡献者和使用者！

---

<div align="center">

**如果这个项目对你有帮助，请给一个 ⭐ Star！**

[⬆ 返回顶部](#-python-automation-toolkit)

</div>
