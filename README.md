# manjeet-aura-ai

> [!CAUTION]
> 🔴 ***IMPORTANT USAGE, QUOTA & RESET NOTICE (READ BEFORE USING)***
>
> * ***No Expiration:** This package uses a permanent free tier (no 14-day or 30-day trial expiration).*
> * ***Daily & Speed Limits:** The default relay uses Google Gemini's free tier (~**550+ requests/day** at **5–15 requests/minute**, expanding up to **15,000+ requests/day** with high-volume fallback models). Heavy automated loops (`while True`) may trigger a temporary `HTTP 429` rate limit.*
> * ***Shared Quota:** Default requests share a global daily pool. For your own dedicated private quota, call `manjeet.aura.ai.set_google_key("AIza_YOUR_KEY")` once (free at `aistudio.google.com`).*
> * ⏰ ***Daily Reset Time:** Daily limits reset automatically every day at **Midnight Pacific Time (PT)** — **1:30 PM IST** in India (12:30 PM IST during US daylight saving time).*

**Aura AI** is a lightweight, zero-dependency Python package that provides structured technical explanations and clean, ready-to-run code in any programming or markup language through a single function call: `manjeet.aura.ai.ask()`.

---

## Features

- **Zero External Dependencies** — Built purely on Python's standard library (`Python >= 3.8`).
- **Structured Answers** — Returns organized **Summary**, **Code**, and **Example / Output** sections by default.
- **`code_only` Mode** — Strips all explanations and markdown fences to return pure, runnable code.
- **Multi-Language (`code_language`)** — Supports Python, C++, C, C#, HTML, CSS, JavaScript, TypeScript, Java, SQL, Go, Rust, PHP, Bash, and more.
- **Conversational Memory** — Optional `keep_history=True` support for follow-up questions.
- **Cross-Platform** — Works seamlessly on Windows, macOS, and Linux.

---

## Installation

Install or upgrade via `pip`:

```bash
pip install --upgrade manjeet-aura-ai
```

---

## Quick Start

```python
import manjeet.aura.ai

answer = manjeet.aura.ai.ask("What is a Python decorator?")
print(answer)
```

---

## Function Reference

### `manjeet.aura.ai.ask(...)`

```python
manjeet.aura.ai.ask(
    question,
    code_only=False,
    code_language=None,
    keep_history=False,
    model=None,
    timeout=45,
    raise_on_error=False,
)
```

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `question` | `str` | *Required* | The question, concept, or coding task to ask Aura AI. |
| `code_only` | `bool` | `False` | When `True`, returns **only** clean, runnable code without prose or markdown fences. |
| `code_language` | `str \| None` | `None` | Forces code output in a specific language (e.g. `"python"`, `"c++"`, `"html"`, `"css"`, `"javascript"`, `"java"`, `"sql"`). |
| `keep_history` | `bool` | `False` | When `True`, remembers previous messages for multi-turn follow-up questions. |
| `model` | `str \| None` | `None` | Optional model override. Uses automatic free-model rotation by default. |
| `timeout` | `int` | `45` | Request timeout in seconds. |
| `raise_on_error` | `bool` | `False` | If `True`, raises an exception on error instead of returning an error string. |

**Returns:** `str` — Structured answer or extracted source code.

---

### Helper Functions

| Function | Description |
| :--- | :--- |
| `ask_code(question, code_language=None, **kwargs)` | Shortcut for `ask(question, code_only=True, code_language=code_language)`. |
| `clear_history()` | Clears stored conversation context when using `keep_history=True`. |
| `set_google_key(api_key)` | Optional: sets a personal Google AI Studio key locally (`~/.manjeet_aura_config.json`). |
| `set_relay_url(relay_url)` | Optional: overrides the default backend relay URL. |
| `set_model(model)` | Optional: sets a default model ID (`"auto"` restores automatic rotation). |

---

## Usage Examples & Expected Outputs

### 1. Structured Answer (Default Mode)

```python
import manjeet.aura.ai

response = manjeet.aura.ai.ask("Write a Python function to reverse a string")
print(response)
```

**Sample Output:**
```markdown
### Summary
Strings in Python can be reversed cleanly using slice notation (`[::-1]`), which steps backward from the end of the string to the beginning.

### Code
```python
def reverse_string(text: str) -> str:
    if not isinstance(text, str):
        raise TypeError("Input must be a string")
    return text[::-1]

print(reverse_string("Aura AI"))
```

### Example / Output
- Input: `"Aura AI"`
- Output: `"IA aruA"`
- Edge Cases: Empty string `""` safely returns `""`; non-string inputs raise `TypeError`.
```

---

### 2. Code Only Mode (`code_only=True`)

```python
import manjeet.aura.ai

code = manjeet.aura.ai.ask("Write a prime number checker", code_only=True)
print(code)
```

**Sample Output:**
```python
def is_prime(n: int) -> bool:
    if not isinstance(n, int) or n <= 1:
        return False
    if n <= 3:
        return True
    if n % 2 == 0 or n % 3 == 0:
        return False
    i = 5
    while i * i <= n:
        if n % i == 0 or n % (i + 2) == 0:
            return False
        i += 6
    return True

if __name__ == "__main__":
    print(is_prime(29))  # True
```

---

### 3. Multi-Language Code Generation (`code_language="..."`)

#### C++ Example
```python
import manjeet.aura.ai

cpp_code = manjeet.aura.ai.ask(
    "Write binary search on a sorted vector",
    code_only=True,
    code_language="c++"
)
print(cpp_code)
```

**Sample Output:**
```cpp
#include <iostream>
#include <vector>

int binarySearch(const std::vector<int>& arr, int target) {
    int left = 0;
    int right = static_cast<int>(arr.size()) - 1;
    while (left <= right) {
        int mid = left + (right - left) / 2;
        if (arr[mid] == target) return mid;
        if (arr[mid] < target) left = mid + 1;
        else right = mid - 1;
    }
    return -1;
}

int main() {
    std::vector<int> nums = {2, 5, 8, 12, 16, 23};
    std::cout << "Index: " << binarySearch(nums, 16) << std::endl;
    return 0;
}
```

#### HTML / CSS Example
```python
import manjeet.aura.ai

html_code = manjeet.aura.ai.ask(
    "Create a modern profile card",
    code_only=True,
    code_language="html"
)
print(html_code)
```

---

### 4. Multi-Turn Conversation (`keep_history=True`)

```python
import manjeet.aura.ai

print(manjeet.aura.ai.ask("Create a Python Student class with name and marks", keep_history=True))
print(manjeet.aura.ai.ask("Now add a method to calculate grade", keep_history=True))

manjeet.aura.ai.clear_history()
```

---

## License

MIT License — Copyright (c) 2026 Manjeet Yadav
