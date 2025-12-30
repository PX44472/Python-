# Python 核心语法：错误与异常处理

## 1. 核心定义

在 Python 中，**错误与异常处理**是一套用于优雅地管理程序运行时出现的错误或意外情况的语法和机制。它允许你的程序在遇到问题时（例如：打开不存在的文件、除以零、访问不存在的列表元素）不会直接崩溃，而是给你一个机会“捕捉”这个错误，并决定接下来如何应对（例如：提示用户、记录日志、尝试备用方案）。

简单来说，它就是程序的“应急预案系统”。

## 2. 关键特征

1.  **异常是对象**：Python 中所有异常都是某个异常类（如 `ValueError`， `TypeError`）的实例。这让我们可以像处理其他对象一样处理它们。
2.  **异常层次结构**：所有异常都继承自一个共同的基类 `BaseException`。最常见的通用异常基类是 `Exception`。这种结构允许我们同时捕捉一类相关的异常。
3.  **主动引发（Raise）**：除了 Python 解释器自动引发异常外，程序员也可以使用 `raise` 关键字主动引发异常，用于表示程序逻辑中的错误状态。
4.  **精确控制处理流程**：使用 `try`， `except`， `else`， `finally` 关键字，可以精确地定义：尝试什么代码、捕捉哪种异常、无异常时做什么、最后无论如何都要做什么。
5.  **可读性与维护性**：将正常的业务逻辑代码和错误处理代码分离，使程序结构更清晰，更容易理解和维护。

## 3. 简单类比

想象你是一位**司机**，你的旅程就是你的**程序**。

*   **正常情况**：你按照计划（代码逻辑）开车（执行程序），一路畅通。
*   **异常情况**：路上突然遇到**施工路障**（这相当于程序运行时遇到的 `FileNotFoundError` 或 `ZeroDivisionError`）。
    *   **不处理异常（没有 try-except）**：你的车直接撞上路障，旅程戛然而止，程序崩溃。
    *   **处理异常（使用 try-except）**：
        *   `try:` 你计划走这条主路。
        *   `except 施工路障:` 你发现了路障，于是立刻执行备用计划——打开导航，**绕行另一条路**（`except` 块中的代码）。旅程（程序）得以继续。
        *   `else:` 如果一路都没遇到路障，你可能会在到达目的地时去洗个车（`else` 块中的代码）。
        *   `finally:` 无论是否遇到路障，是否绕行，你到达目的地后都需要**把车停进车位**（`finally` 块中的代码，例如关闭文件、释放网络连接）。

## 4. 代码示例

```python
# 示例 1: 基本的 try-except，处理除零错误
def divide_numbers(a, b):
    """
    演示基本的异常捕捉。
    """
    try:
        # 尝试执行可能出错的代码
        result = a / b
        print(f"{a} 除以 {b} 的结果是：{result}")
    except ZeroDivisionError:
        # 如果发生了 ZeroDivisionError 异常，执行这里的代码
        print("错误：除数不能为零！")

# 测试
divide_numbers(10, 2)  # 正常执行
divide_numbers(10, 0)  # 触发异常，被except块捕获

print("-" * 30)

# 示例 2: 处理多种异常，获取异常信息
def process_list(my_list, index):
    """
    演示捕捉多种异常，并使用 as 关键字获取异常对象。
    """
    try:
        value = my_list[index]
        print(f"列表中索引 {index} 处的值是：{value}")
        # 模拟一个类型转换错误
        num = int(value)
    except IndexError as e:
        # 捕捉索引错误
        print(f"索引错误：{e}。列表长度只有 {len(my_list)}。")
    except (ValueError, TypeError) as e:
        # 用一个元组同时捕捉多种异常
        print(f"值或类型错误：{e}。无法将 '{value}' 转换为整数。")
    except Exception as e:
        # 捕捉其他所有未预见的异常 (谨慎使用，通常应捕捉具体异常)
        print(f"发生了未知错误：{e}")

# 测试
my_list = ["10", "20", "abc"]
process_list(my_list, 1)   # 正常
process_list(my_list, 5)   # 触发 IndexError
process_list(my_list, 2)   # 触发 ValueError

print("-" * 30)

# 示例 3: 使用 else 和 finally
def read_file(filename):
    """
    演示 else（无异常时执行）和 finally（无论是否异常都执行）。
    """
    file = None  # 初始化文件对象
    try:
        file = open(filename, 'r', encoding='utf-8')
        content = file.read()
        # 这里可能会有读取相关的其他错误，但我们先假设成功
    except FileNotFoundError:
        print(f"错误：找不到文件 '{filename}'。")
        return None
    except IOError:
        print(f"错误：读取文件 '{filename}' 时发生IO错误。")
        return None
    else:
        # 只有在 try 块中没有发生任何异常时，才会执行这里
        print("文件读取成功！")
        return content  # 返回读取的内容
    finally:
        # 无论 try 块中是否发生异常，finally 块中的代码都会执行
        # 这是释放资源（如关闭文件）的绝佳位置
        if file:
            file.close()
            print(f"文件 '{filename}' 已确保关闭。")

# 测试
content = read_file("example.txt")  # 假设这个文件不存在
# content = read_file("一个存在的文件.txt") # 可以用一个存在的文件测试

print("-" * 30)

# 示例 4: 主动引发异常 (raise)
def set_age(age):
    """
    演示在逻辑检查不通过时，主动引发异常。
    """
    if not isinstance(age, int):
        # 引发一个类型错误
        raise TypeError("年龄必须是一个整数。")
    if age < 0 or age > 150:
        # 引发一个值错误，并附带自定义信息
        raise ValueError(f"年龄 {age} 不合法，必须在 0 到 150 之间。")
    print(f"年龄设置为：{age}")

# 测试
try:
    set_age(25)    # 正常
    set_age(-5)    # 触发 ValueError
    set_age("三十") # 触发 TypeError
except (ValueError, TypeError) as e:
    print(f"设置年龄时出错：{e}")
```

## 5. 常见问题

### Q1: `except Exception:` 和 `except:` 有什么区别？哪个更好？

*   **`except Exception:`**：这会捕捉所有继承自 `Exception` 类的异常。这是大多数用户自定义异常和内置非系统退出异常的基类。这是一个相对宽泛但可控的捕捉方式。
*   **`except:`**（或 `except BaseException:`）：这会捕捉**所有**异常，包括像 `KeyboardInterrupt`（用户按Ctrl+C中断）和 `SystemExit`（程序退出）这样的系统级异常。这通常是个**坏习惯**，因为它可能让你意外地掩盖了你想退出的信号。

**建议**：**尽可能捕捉具体的异常**（如 `ValueError`， `FileNotFoundError`）。使用 `except Exception:` 作为兜底方案来处理你未能预见的错误，并且要记录日志。尽量避免使用裸的 `except:`。

### Q2: 什么时候应该使用异常处理？什么时候应该用普通的 if 条件检查？

这是一个关于“请求原谅比请求许可更容易”（EAFP） vs “三思而后行”（LBYL）的编程风格问题。

*   **EAFP (Easier to Ask for Forgiveness than Permission)**：这是Python推崇的风格。**先假定操作会成功，如果发生异常，再处理它。** 这就是 `try-except` 做的事情。它通常更直接，避免了冗长的前置检查，并且在并发环境下更安全（因为检查状态和实际操作之间，状态可能改变）。

    ```python
    # EAFP 风格
    try:
        value = my_dict[key]
    except KeyError:
        value = default_value
    ```

*   **LBYL (Look Before You Leap)**：**在执行操作前，先用条件语句检查一切是否就绪。**

    ```python
    # LBYL 风格
    if key in my_dict:
        value = my_dict[key]
    else:
        value = default_value
    ```

**如何选择**：
*   当错误是**可预见的、正常的程序流程的一部分**时（例如检查用户输入），两者都可以，`if` 可能更清晰。
*   当操作本身**就很可能失败**，且失败是**特殊情况**时（例如打开网络文件、访问可能不存在的资源），**`try-except` 通常是更好、更地道的选择**。