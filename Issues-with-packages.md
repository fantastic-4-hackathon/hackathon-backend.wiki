# fix issue with extract-msg package

After you run the install requirments.txt

navigate to this folder in myenv (virtual environment)

`myenv\extract_msg\msg_classes\message_base.py`

In the message_base.py file replace line `1216` with the blow code

```python
formatter = (lambda name, value: f'<b>{name}:</b>&nbsp;{inputToString(htmlSanitize(value), self.stringEncoding).encode("ascii", "xmlcharrefreplace").decode()}')
```