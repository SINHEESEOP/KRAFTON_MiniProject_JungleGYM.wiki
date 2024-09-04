# dotenv 
- dotenv 란 환경변수를 설정하는 패키지입니다. 윈도우에서 파이썬을 설치할 때 [시스템속성]-[환경변수]-[시스템변수] 에서 설정한 기억이 있나요? 
우리는 보통 남들에게 노출되면 안되는 데이터 (서버 주소, 카카오 Maps api 키, 비밀번호 등등) 또는 프로젝트에서 필요한 설정 등을 저장소(GITHUB)에 올리지 않고 `.env` 파일에 보관합니다. 파이썬 뿐만 아니라 nodejs 등 대부분 지원할겁니다 아마도
## 사용된 장소
```py
# run.py

from app import create_app
from dotenv import load_dotenv

...
load_dotenv()
...

if __name__ == "__main__":
    app.run("0.0.0.0", port=5000, debug=True)
```
```
# .env

SCHEME_MONGO_URI=몽고DB URI
JWT_SECRET_KEY=JWT 비밀 키
```
```python
# app/__init__.py

from flask import Flask, redirect, render_template
from flask_pymongo import PyMongo
import os

mongo = PyMongo()

def create_app():
    app = Flask(__name__)
    app.config["MONGO_URI"] = os.getenv("SCHEME_MONGO_URI") # 몽고DB URI
    app.config["JWT_SECRET_KEY"] = os.getenv("JWT_SECRET_KEY") # JWT 비밀 키
    app.config['JWT_TOKEN_LOCATION'] = ['headers', 'query_string']
    ...
...
```

### 참조 키워드
- URI
- 비밀키