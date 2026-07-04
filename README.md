# Cable Reel Return Form / 退盘申请表生成器

从业务订单 Excel 文件中提取客户信息，自动生成退盘申请表 Word 文档。

## 用途

- 读取业务订单 .xls/.xlsx，提取客户名称、订单日期、物料信息
- 填入退盘申请表 Word 模板
- 电缆盘规格和数量留空，供手动填写

## 使用方式

```bash
python "G:\python\Document_Generation\退盘申请表生成器\退盘申请表生成器.py" "<order-file-path>"
```

## 输出

- 文件：`退盘申请表-{客户名}-{YYYYMMDD}.docx`
- 自动填入：客户信息、订单日期、物料明细
- 手动填写：电缆盘规格、数量
