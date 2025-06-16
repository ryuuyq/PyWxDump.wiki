```python
import win32clipboard
def copy_files_to_clipboard000(file_paths):
    """
    将文件路径复制到剪贴板，支持微信 Ctrl+V 粘贴发送。
    :param file_paths: 一个文件路径组成的列表
    """

    # 1. 构造 CF_HDROP 格式的数据
    # 每个文件路径用 null 字符分隔，末尾再加一个 null 字符
    files_str = ("\0".join(file_paths)) + "\0\0"
    files_encoded = files_str.encode('utf-16le')

    # 2. 构造 DROPFILES 结构（偏移从0开始）
    DROPFILES_STRUCT = struct.pack('IiiiI',
        20,     # DROPFILES.pFiles = 20 (结构体大小)
        0, 0,   # pt (unused)
        0,      # fNC = 0
        1       # fWide = True (Unicode)
    )

    data = DROPFILES_STRUCT + files_encoded

    # 3. 设置剪贴板
    win32clipboard.OpenClipboard()
    win32clipboard.EmptyClipboard()
    win32clipboard.SetClipboardData(win32con.CF_HDROP, data)
    win32clipboard.CloseClipboard()

    print("✅ 文件路径已复制到剪贴板，可在微信 Ctrl+V 粘贴发送。")
```