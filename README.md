# Python--my03
文本
import string

def text_statistics(file_path):
    """统计文本文件的字符数、单词数、行数"""
    try:
        with open(file_path, 'r', encoding='utf-8') as f:
            lines = f.readlines()
        
        # 统计行数
        line_count = len(lines)
        # 统计字符数（含空格、标点）
        char_count = sum(len(line) for line in lines)
        # 统计单词数（按空格分割，剔除标点）
        word_count = 0
        for line in lines:
            # 去除每行首尾空格，替换标点为空格
            clean_line = line.strip().translate(str.maketrans('', '', string.punctuation))
            words = clean_line.split()
            word_count += len(words)
        
        print(f"\n===== 文本统计结果 =====")
        print(f"总行数：{line_count}")
        print(f"总字符数（含空格标点）：{char_count}")
        print(f"总单词数（剔除标点）：{word_count}")
    
    except FileNotFoundError:
        print(f"❌ 错误：未找到文件 {file_path}")
    except Exception as e:
        print(f"❌ 发生错误：{str(e)}")

# 调用函数（替换为你的文本文件路径）
text_statistics("sample.txt")
