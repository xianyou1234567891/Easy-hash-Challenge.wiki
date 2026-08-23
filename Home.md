Welcome to the Easy-hash-Challenge wiki!

# Easy Hash Collision Challenge

## 题目
def easy_hash(a, hash_len = 256, padding = ''):
    value = 0
    count = 1
    item_list = []
    salt = ("FooDog17CharsGo!!" * 2) + padding
    for i in (str(a) + salt):
        item_list.append(f"{count}{ord(i):07d}")
        count += 1
    data = int(''.join(item_list))    
    data <<= hash_len - (len(bin(data)) % hash_len)
    item_list = []
    while data > 0:
        item_list.append(data - ((i := data >> hash_len) << hash_len))
        data = i
    for i in item_list:
        value ^= i
        shift = ((i & 0xFF) + 4) % hash_len
        value = ((value << shift) | (value >> (hash_len - shift))) & ((1 << hash_len) - 1)
    return format(value, f'0{hash_len // 4}x')

## 目标
找到任意一对 a, b，使得：
- a != b
- easy_hash(a) == easy_hash(b)

## 规则
- 输入必须是字符串
- hash_len 和 padding 保持默认

## 验证方法
运行以下命令验证你的碰撞对：
python -c "print(easy_hash('你的a') == easy_hash('你的b') and '你的a' != '你的b')"

## 奖品
第一个提交有效碰撞对的人，我会在 README 中置顶致谢！