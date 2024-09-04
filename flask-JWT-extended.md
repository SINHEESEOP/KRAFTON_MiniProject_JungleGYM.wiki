# jwt
## 동작
- 먼저 JWTManager 인스턴스를 생성합니다. JWT Manager 인스턴스를 생성하기 전 설정을 추가합니다.(flask_pymongo 패키지 기준임, 다른 패키지는 다를 수 있음) 인스턴스란 일반적으로 실행중인 임의 프로세스, 클래스의 현재 생성된 오브젝트를 가리킵니다. (위키백과 참조)
```py
from flask import Flask
from flask_jwt_extended import JWTManager
from dotenv import load_dotenv

# 비밀키를 노출시키지 않게 하기 위해 dotenv 설정
load_dotenv()

app = Flask(__name__)

# flask_pymongo 는 flask 를 위한 pymongo 패키지라서 flask에 설정을 추가하는 듯

# JWT 를 위한 SECRET KEY 를 생성합니다.
# 이 비밀 키를 통해 암호화된 토큰을 복호화 할 수 있으니 숨겨놔야겠죠?
app.config["JWT_SECRET_KEY"] = os.getenv("JWT_SECRET_KEY")
# JWT가 허용하는 방법을 전역적으로 구성할 수 있습니다.
app.config['JWT_TOKEN_LOCATION'] = ["headers", "cookies", "json", "query_string"]
# 더 있긴 한데 생략

# 어디까지나 flask를 위한 jwt 패키지라서 이렇게 하는거임
jwt = JWTManager(app)

# auth 권한이 끊혔을 때 자동으로 동작하기 위해 작성되었습니다.
@jwt.unauthorized_loader
def custom_unauthorized_response(_err):
    return redirect(url_for('auth.login'))
```
## login
```py
# app/auth/routes 27줄

@auth_bp.route('/login', methods=['GET', 'POST'])
def login():
  if request.method == 'POST':
    user_id=request.form.get('user_id')
    password=request.form.get('password')

    ######### 예외처리 부분 ###########
    
    # JWT 토큰을 생성합니다.
    access_token = create_access_token(identity=request.form.get('user_id'))
    
    # response 를 생성합니다.
    response = make_response({'result': 'success'})

    # JWT 엑세스를 포함한 JWT 토큰 쿠키를 설정합니다. 
    # JWT_CSRF_IN_COOKIES 속성이 True 인 경우 CSRF 쿠키를 설정합니다. 
    ## (우리 프로젝트는 Default 값이 True 라서 추가로 설정하지 않아도 저장되어있습니다.)
    # [개발자환경]-[Application]-[Storage]-[Cookies]
    ## 쿠키 스토리지에 보관된 access_token_cookie 은 JWT 토큰을 의미합니다.
    ## 쿠키 스토리지에 보관된 csrf_access_token 은 CSRF 쿠키를 의미합니다.
    set_access_cookies(response, access_token)
    # response 는 make_response 에서 생성된 결과를 실행합니다.
    return response
  return render_template('login.html')

```
## logout
```py
@auth_bp.route('/logout', methods=['POST'])
def logout():
  response = jsonify({'result': 'success', "msg": "logout successful"})
  # 로그아웃을 하는 핵심 부분 입니다.
  # 말 그대로 cookie 에 저장된 토큰과 csrf 설정을 제거합니다.
  # 이 api를 호출시기면 [개발자환경]-[Application]-[Storage]-[Cookies] 에 추가되었던 
  # access_token_cookie, csrf_access_token 가 제거되는 모습을 볼 수 있습니다.
  unset_jwt_cookies(response)
  return response
```
## 그래서 이걸 어떻게 쓰는데?
### @auth_bp.route('/myinfo', methods=['GET'])
```py
@auth_bp.route('/myinfo', methods=['GET'])
```
- 우리가 흔히? 아는 블루프린터를 활용해 route를 연결하는 부분입니다. /auth/myinfo 주소로 GET 요청을 보내면 동작을 하겠죠?
### def 함수():
```py
@auth_bp.route('/myinfo', methods=['GET'])
def protected():
```
- /auth/myinfo 주소로 GET 요청 즉 api 호출이 되면 하게 될 동작을 기술하는 부분입니다.
### @jwt_required(locations=['cookies'])
```py
@auth_bp.route('/myinfo', methods=['GET'])
@jwt_required(locations=['cookies'])
def protected():
```
- `@jwt_required` 데코레이터를 추가하게 된다면 엔드포인트 (/auth/myinfo)를 호출 할 때 유효한 JWT 토큰이 있어야합니다.
- 유효한 JWT 토큰이 없는 호출을 막아 보호하는 데코레이터 입니다.
- 로그인을 하지 않은 사람이 누군가 만들어놓은 모임을 삭제한다거나 남이 내 정보를 마음대로 바꾸거나 하면 안되겠죠?
#### 막아주는건 알겠는데 그럼 어떻게 호출을 보내야?
```js
// cookie 에 저장된 csrf access 토큰을  추출하는 함수입니다.
function getCookie(name) {
  const value = `; ${document.cookie}`;
  const parts = value.split(`; ${name}=`);
  if (parts.length === 2) return parts.pop().split(';').shift();
}
```
```js
// fetch를 통해 api를 호출하는 함수입니다.
const getMyInfo = async (event) => {
  const response = await fetch('/myinfo', {
    method: 'POST',
    credentials: 'same-origin',
    headers: {
      // cookie에 저장된 csrf access 토큰을 헤더에 추가해 함께 보내는게 핵심입니다.
      'X-CSRF-TOKEN': getCookie('csrf_access_token'), 
    },
    body: new FormData(event.target)
  });
  const result = response.json();
  return result;
}
```
```js
// jquery ajax를 통해 api를 호출하는 함수입니다. (혹시나 안된다면 credentials 를 추가해보세요)
function getMyInfo() {
  $.ajax({
    type: "POST",
    url: "/myinfo",
    data: { ... }, // FormData
    headers: {
      // cookie에 저장된 csrf access 토큰을 헤더에 추가해 함께 보내는게 핵심입니다.
      'X-CSRF-TOKEN': getCookie('csrf_access_token'),
    },
    success: function (response) {
      // 동작 추가
    }
  })
}
```
  
### 참조
- [flask-jwt-extended 공식문서](https://flask-jwt-extended.readthedocs.io/)