## Volley를 이용하여 Json 파싱
<br>
기본적으로 모든 데이터 파싱은 Controller package에서 제어
<br>
요청 url 기본 형식은 아래와 같다.<br>
<br>
ServerRequest.ServerUrl + "Data Model/method?"+"param name="+"value"+"&"...
<br>
//ServerRequest.ServerUrl은 data값이 포함되지 않은 요청할 기본 server url이다.
<br>

<br>

만들어진 url은 SeverRequest.java class의 method를 통해 서버와 통신한다.

request, response의 함수들이 정의되어 있다.



요청 후 파싱된 데이터는 DataInstance class에 저장되어 view에서 접근 가능하다.

DataInstance의 데이터들은 public static 변수로 지정되어 있어 activity에서나 controller에서나 다 접근가능하다.

<br>

흐름 
<br><br>

##### 1) Activity

view에서 받은 값들로 url생성 >  ServerRequest 함수 호출 <br>

##### 2) ServerRequest

activity에서 넘겨받은 url을 JSON request/response 함수로 요청(url을 server에 요청)

DataInstance에 파싱 값 저장<br>

##### 3) Activity

DataInstance에 접근해 파싱 값 내려 받아 연산 수행
<br>
<br>
<br>
#### 1.User

JoinActivity, LoginActivity에서 이용. 처음 접속 시에 이용한다.
<br>

같은 함수에서 url에 따라 Login/Join action을 처리한다.
<br>
```java
public static void sendUserRequest(Context context, String url){ 
RequestQueue queue = Volley.newRequestQueue(context);

JsonObjectRequest jsonObjectRequest = new JsonObjectRequest(Request.Method.GET, url,
         new Response.Listener<JSONObject>() {
             @Override
             public void onResponse(JSONObject response) {
                    try {
                        //getString()으로 받아올 json 데이터의 name을 넣어주고 그에 맞는 값들을 바로 user 객체 생성자에 넣어 생성해 준다.
                        // 생성 후에 ServerRequest의 instanceuser에 담아 함수를 호출한 후 값을 전달받는다.
 
                        User user = new User(response.getString("id"), response.getString("name"), response.getString("password"), Integer.parseInt(response.getString("lang"))
                        , null, Integer.parseInt(response.getString("for_taboo")));
                        DataInstance.setUser(user);
 
                     } catch (JSONException e) {
                        e.printStackTrace();
                    }
 
             }
         }, new Response.ErrorListener() {
     @Override
     public void onErrorResponse(VolleyError error) {
 
     }
 });
 // queue에 Request를 추가해준다.
 queue.add(jsonObjectRequest);
```

<br>
##### Activity(view)에서 이용방법
<br>
LoginActivity에서는 기존의 user데이터를 검색하는 request를 줘야한다.
<br>
<br>

Login url = `GET /v1/users/login?{VALUES=PARAMS}` HTTP/1.1
<br>
#### {VALUES=PARAMS} :

| VALUES   | PARAMS  |
| -------- | ------- |
| name     | sejin   |
| password | 1234dwd |
<br>
```java
 //ServerRequest.Server은 parameter가 포함 안된 기본 서버 url이다. ServerAPI에서 처리하는 형식대로 String을 만들어 보내준다.
String url = ServerRequest.ServerUrl; 
url += "users/login?name="+ etID.getText().toString()+"&password="+etPassword.getText().toString();   ServerRequest.sendUserRequest(getApplicationContext(), url);`
```
<br>
<br>
User의 id와 password value를 가지고 request를 요청한다. (user/login?)
<br>


join url = `GET /v1/users/new?{VALUES=PARAMS}` HTTP/1.1
<br>
#### {VALUES=PARAMS} :
<br>
| VALUES                | PARAMS |
| --------------------- | ------ |
| foreigners[name]      | jubee  |
| foreigners[password]  | 1234   |
| foreigners[lang]      | 1      |
| foreigners[keep]      | NULL   |
| foreigners[for_taboo] | 6      |


<br>
<br>
JoinActivity에서는 새로운 user데이터를 생성한다.(user/new?)

유저 생성에서만 바로 데이터를 생성할 수 있게 String을 명령문 삽입 형식의 데이터로 만들어 준다. foreigners[param_name]
<br>

<br>

위의 형식을 name과 value를 넣었을 때 바로 만들어주는 함수를 이용한다.
<br>
ServerRequest에 있는 joinURL 형식으로 변환하는 함수

```java
  public static String joinURL(String name, String value){
        return "foreigners["+name+"]="+value;
    }
```
<br>
<br>
위의 함수를 이용하여 URL을 만들어 준다.
<br>
```java
String url = ServerRequest.ServerUrl; 
url += "users/new?"+ServerRequest.joinURL("name", id)+"&"+ServerRequest.joinURL("password", password)+"&"
                + ServerRequest.joinURL("lang", language)+"&" + ServerRequest.joinURL("for_taboo", String.valueOf(Taboo));
        ServerRequest.sendUserRequest(getApplicationContext(), url);
```

<br>
<br>
#### 2.Menu

Menu의 요청 값은 Store의 beacon_id이다.

beacon_id를 요청하면 menu의 데이터를 JSONArray로 list로 주어진다. 이에 따라 Menu의 값을 list로 파싱하여 이용한다.

Activity(view)에서 요청

```java
ServerRequest.sendQuickMenuRequest(getApplicationContext(), ServerRequest.SeverUrl+"streets/all_around_menus?beacon_dna=uzqxdbpwheomjatgklrs170350"); 
//뒤에 값은 beacon_uuid의 임시값이다.
```


이를 통해 받아오는 데이터는 많다.

 Store, menu정보, imageRequest까지 연쇄되어 이루어져야 한다.
public static로 ArrayList 제어 변수를 만들어 Menu를 list로 받아와 Store 객체의 data로 삽입하고 읽는다.


```java
//store id를 먼저 받아와 Store 객체를 생성한 후
sendStoreRequest(publiccontext, url);

//Menu를 JSONArray로 받아와 store객체에 Arraylist로 삽입한다.
JSONArray datas = response.getJSONArray("menu");
int size = datas.length();
for(int i=0; i<size; i++)
{

  MenuIndex = i;
  instanceMenu[MenuIndex] = new Menu();
  instanceMenu[MenuIndex].setMenuId(datas.getJSONObject(i).getString("id"));	instanceMenu[MenuIndex].setPrice(Integer.parseInt(datas.getJSONObject(i).getString("price")));

String imageURL = datas.getJSONObject(i).getJSONObject("picture").getString("url");
instanceMenu[MenuIndex].setIsQuickMenu(Boolean.parseBoolean(datas.getJSONObject(i).getString("quick_menu")));
url = ServerRequest.SeverUrl;
url += "transfer/menu_pan?menu_id="+instanceMenu[MenuIndex].getMenuId() +
"&lang_id="+1;
  
//각 메뉴의 정보를 사용자 설정언어로 번역한 data를 요청한다
sendMenuTransferRequest(publiccontext, url, MenuIndex);

//imageRequest
if(imageURL.equals(null)){
	instanceMenu[MenuIndex].setMenuImage(null);
}
else{
	final int finalMenuIndex = MenuIndex;
	ImageRequest request = new ImageRequest(imageURL,
new Response.Listener<Bitmap>() {
@Override
public void onResponse(Bitmap bitmap) {
	instanceMenu[finalMenuIndex].setMenuImage(bitmap);
}
}, 0, 0, null,
	new Response.ErrorListener() {
	public void onErrorResponse(VolleyError error) {
	instanceMenu[finalMenuIndex].setMenuImage(null);
}
});
}

}
//앞서 만든 store 객체를 DataInstance의 store list에 추가한다
instanceStore.setMenus(instanceMenu);
DataInstance.store.add(instanceStore);
DataInstance.storeIndex=(DataInstance.storeIndex+1)%10;
}
```


Store는 한 번에 10개의 데이터가 저장될 수 있고 그 후 갱신된다.
DataInstance에서 이러한 객체들을 관리해 view에서 접근해 파싱 정보를 얻어갈 수 있다.
