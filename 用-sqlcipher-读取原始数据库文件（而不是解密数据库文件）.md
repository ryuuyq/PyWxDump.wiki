已经有大佬解决了这个问题，参考：https://zhuanlan.zhihu.com/p/697742944


### 使用pysqlcipher3打开微信数据库 demo
```python
import hashlib
# pip install rotki-pysqlcipher3
from pysqlcipher3 import dbapi2 as sqlite

KEY_SIZE = 32
SALT_SIZE = 16
DEFAULT_PAGESIZE = 4096
DEFAULT_ITER = 64000

def make_cipher_key(db_path, password):
    f = open(db_path, "rb")
    mac_salt = f.read(SALT_SIZE)
    f.close()
    rawKey = bytes.fromhex(password)
    mac_key = hashlib.pbkdf2_hmac('sha1', rawKey, mac_salt, DEFAULT_ITER, KEY_SIZE)
    return (mac_key + mac_salt).hex()
    
def open_wcdb(db_path, password):
    # 扩展出真实的密钥
    realKey = make_cipher_key(db_path, password)
    _db = sqlite3.connect(db_path)
    _db.execute("PRAGMA wal_autocheckpoint = 0;")
    _db.execute("PRAGMA checkpoint_fullfsync = true;")
    _db.execute("PRAGMA temp_store = 1;")
    _db.execute("PRAGMA key = \"x'{}'\";".format(realKey))
    # 这两步操作必须在set database key之后
    _db.execute("PRAGMA cipher_compatibility = 3;")
    _db.execute("PRAGMA cipher_page_size = 4096;")
    _db.execute("PRAGMA journal_mode = \"WAL\";")
    return _db
    

if __name__ == "__main__":
    file_path = r"D:\MicroMsg.db"
    # 这个是微信服务器下发的key
    key = "0C1ADFFBE53345BAA59C748B7660EAC8542AD78C64FC422F9B278E5336EE3EB0"
    db = open_wcdb(file_path, key)
    result = db.execute("SELECT userName FROM Contact limit 100;").fetchall()
    print(result)
```

### 使用第三方数据库查看工具打开

工具是Database Viewer For Sqlite。

用真实的Key(选择rawKey，前两个字符必须是0x)+自定义配置(4096+64000+SHA1+SHA1)，也可以成功打开。