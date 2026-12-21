# manjeet-aura-ai

Universal Python AI wrapper using `import manjeet.aura.ai`.

## Installation
```bash
pip install manjeet-aura-ai
```

## Usage
```python
import manjeet.aura.ai

# Ask any question
print(manjeet.aura.ai.ask("Explain Python decorators"))

# Get code only
code = manjeet.aura.ai.ask("Write a Python prime number checker", code_only=True)
print(code)
```