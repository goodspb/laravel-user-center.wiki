## 1. WEB 应用流程
### 1.1. 获取 Authorization Code
客户端打开 OAuth 服务器的 **oauth/authorize** 页面，示例如下：

	GET http://user-center.dev/oauth/authorize?
	client_id=the_client_id&
	redirect_uri=http://client.local/callback&
	response_type=code&
	scope=userinfo&
	state=1234567890

参数解释：

	client_id (必要参数)		- 客户端在 OAuth 服务器注册的 id
	redirect_uri (必要参数)		- 客户端在 OAuth 服务器注册的回调地址，用来接收 Authorization Code 的回调地址
	response_type (必要参数)	- 固定值 'code'
	scope (必要参数)			- 客户端想要获取资源的权限代码，可同时指定多个，用逗号分隔：目前只有 userinfo (用户信息)
	state (可选参数)			- 随机字符串，当 Authorization Code 获取成功时，此参数会返回给客户端，可以用来防范 CSRF 攻击

在发送过程中，Oauth服务器会先后跳转到用户登录页面及用户授权确认页面；  
如果用户确认授权，客户端会被重定向到 **redirect_uri**，且会附带 Authorization Code，如下所示：

	http://client.local/callback?code=XYZ123&state=1234567890

如果用户不同意授权，客户端会被重定向到 **redirect_uri**，且会附带错误信息，如下所示：

	http://client.local/callback?error=access_denied

如果请求失败，如 client_id 错误，OAuth 服务器将返回类似如下格式的JSON数据：

	{"status":400,"error":"bad_request","error_message":"Client authentication failed"}

### 1.2. 获取 Access Token
客户端获取 Authorization Code 成功后，就可以用它向 OAuth 服务器发送请求 **oauth/access_token** 来获取 Access Token，示例如下：

	POST http://user-center.dev/oauth/access_token?
	grant_type=authorization_code&
	client_id=the_client_id&
	client_secret=the_client_secret&
	redirect_uri=http://client.local/callback&
	code=XYZ123&
	scope=userinfo

参数解释：

	grant_type (必要参数)		- 固定值 'authorization_code'
	client_id (必要参数)		- 客户端在 OAuth 服务器注册的 id
	client_secret (必要参数)	- 客户端在 OAuth 服务器注册时获取到的密码
	redirect_uri (必要参数)		- 客户端在 OAuth 服务器注册的回调地址
	code (必要参数)				- 在 1.1. 获取的 Authorization Code
	scope (必要参数)			- 客户端想要获取的资源，与 1.1. 的 scope 保持一致
	
**重要**：redirect_uri 与 scope 要跟 **1.1.** 发送的值保持一致;

如果请求成功，OAuth 服务器将返回类似如下格式的 JSON 数据：

	{
		"access_token":"lfd7QK3uvZV8xOgoBYbmKNKD1JMmn9gnu70ePdBH",
		"token_type":"bearer",
		"expires":1423473111,
		"expires_in":3600,
		"refresh_token":"M02XNWFEQw8UncDfVkXWuNigZpi8sOJiOyjln7kx",
		"refresh_token_expires":1424074311,
		"refresh_token_expires_in":604800
	}

如果请求失败，OAuth 服务器将返回类似如下格式的 JSON 数据：

	{
		"error":"invalid_request",
		"error_description":"The user credentials were incorrect."
	}

### 1.3. 通过 Access Token 获取用户资源
客户端获取 Access Token 成功后，就可以用它向 OAuth 服务器请求用户资源，示例如下：

	GET https://user-center.dev/api/profile?access_token=aKmsEfsLLmLDpJneSTmyykYYNe4jKiwvn20YAb6v

如果请求成功，OAuth 服务器将返回类似如下格式的 JSON 数据：

	{
             "status": true,
             "code":0,
             "message": "xxx",
             "data": {
		"id":"1000",
		"username":"xxx",
		"email":"xxxx@gmail.com",
		"mobile":"137XXXXXXXX",
		"avatar": "http://user-center.dev/uploads/avatar/4d/4cCxdfdsfagsdfdsfsfsadfsdfsd.png",
		"nickname":"xxxxx",
		"sex": 0, //0表示未知，1表示男，2表示女
		"province": 1, 
		"city": 2,
                "area": 3,
		"description": "xxxxx",
             }
	}

如果请求失败，OAuth 服务器将返回类似如下格式的 JSON 数据：

	{
		 "status": true,
                 "code":0,
                 "message": "xxx",
	}

### 1.4. 刷新 Access Token
获取到的 Access Token 都有过期时间，默认是一小时（具体请参考 **expires**（Unix时间戳） 和 **expires_in**（Access Token有效秒数））。Access Token 过期后，可通过像 OAuth 服务器发送请求 **oauth/access_token** 来获取新的 Access Token，示例如下：

	POST http://user-center.dev/oauth/access_token?
	grant_type=refresh_token&
	client_id=the_client_id&
	client_secret=the_client_secret&
	refresh_token=XYZ123

如果请求成功，OAuth 服务器将返回类似如下格式的 JSON 数据（与 **1.2.** 格式相同）：

	{
		"access_token":"5TAXy7Vzuc7dUzlHdiW4TjeSxQxUSDL0ilSNTI0k",
		"token_type":"bearer",
		"expires":1423479469,
		"expires_in":3600,
		"refresh_token":"28OEqKQMVXqkQI2OQ4SyCfBAQFiAqfuWLvoUmraK",
		"refresh_token_expires":1424080669,
		"refresh_token_expires_in":604800
	}

如果请求失败，OAuth 服务器将返回类似如下格式的 JSON 数据：

	{"error":"invalid_request","error_description":"The request is missing a required parameter......"}

如果 `refresh_token无效` ，将返回如下 JSON :

        {"error":"invalid_refresh","error_description":"The refresh token is invalid."}

**注意：**

> Refresh Token 一样存在过期时间，默认是7天（具体参考 **refresh_token_expires** 和 **refresh_token_expires_in**）；  
> 请求 **oauth/refresh_token** 同样会产生新的 Refresh Token，旧 Refresh Token 自动失效；  
> Refresh Token 过期后，需重新返回执行 **1.1.** 。