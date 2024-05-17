# 初始化 SDK

```golang
package login

import (
	ga "github.com/ncuhome/GeniusAuthoritarianClient"
)

var GeniusApi *ga.Client
var GeniusRpc *ga.RpcClient

func init() {
	GeniusApi = ga.NewClient(
		"v.ncuos.com",
		"YOUR_APP_CODE",
		"YOUR_APP_SECRET",
		// 生产环境必须使用设置了 Timeout 的 Http Client
		http.DefaultClient)

	var err error
	GeniusRpc, err = GeniusApi.NewRpcClient("v-app.ncuos.com:443")
	if err != nil {
		panic(err)
	}
}
```

# 登录接口

```golang
import (
	"context"
	"github.com/gin-gonic/gin"
	ga "github.com/ncuhome/GeniusAuthoritarianClient"
	"google.golang.org/grpc/codes"
	"google.golang.org/grpc/status"
)

func Login(c *gin.Context) {
	var f struct {
		Token string `json:"token" form:"token" binding:"required"`
	}
	if c.ShouldBind(&f) != nil {
		c.Abort()
		return
	}

	info, err := login.GeniusApi.VerifyToken(&ga.RequestVerifyToken{
		Token:     f.Token,
		ClientIp:  c.ClientIP(),
		GrantType: "refresh_token",
		// 你可以在 token 中添加自定义载荷
		Payload:   "YOUR_PAYLOAD",
	})
	if err != nil {
		c.Abort()
		return
	}

	// 可选，修改载荷内容
	tokens, err := login.GeniusApi.ModifyPayload(&ga.RequestModifyPayload{
		Token:       info.RefreshToken,
		Payload:     info.Name,
		AccessToken: true,
	})
	if err != nil {
		c.Abort()
		return
	}

	callback.Success(c, gin.H{
		"access_token":  tokens.AccessToken,
		"refresh_token": tokens.RefreshToken,
	})
}
```

# 刷新令牌接口

```golang
import (
	"context"
	"github.com/gin-gonic/gin"
	ga "github.com/ncuhome/GeniusAuthoritarianClient"
	"github.com/ncuhome/GeniusAuthoritarianClient/rpc/appProto"
	"google.golang.org/grpc/codes"
	"google.golang.org/grpc/status"
)

func RefreshToken(c *gin.Context) {
	var f struct {
		Token string `json:"token" form:"token" binding:"required"`
	}
	if c.ShouldBind(&f) != nil {
		c.Abort()
		return
	}

	res, err := login.GeniusRpc.RefreshToken(context.Background(), &appProto.RefreshTokenRequest{
		Token: f.Token,
	})
	if err != nil {
		if status.Code(err) == codes.Unauthenticated {
			c.Abort()
			return
		}
		c.Abort()
		return
	}

	callback.Success(c, gin.H{
		"access_token": res.AccessToken,
	})
}
```

# 校验令牌中间件

```golang
package middlewares

import (
	"github.com/gin-gonic/gin"
	"google.golang.org/grpc/codes"
	"google.golang.org/grpc/status"
	"log"
)

// Auth 鉴权中间件
func Auth() func(c *gin.Context) {
	parser, err := login.GeniusRpc.NewJwtParser()
	if err != nil {
		log.Fatalln(err)
	}
	
        // 可选，打印或上报连接异常
	parser.OnError = func(err error) {
		log.Println(err)
	}
	
	return func(c *gin.Context) {		
		claims, valid, err := parser.ParseAccessToken(c.GetHeader("Authorization"))
		if err != nil {
			if status.Code(err) == codes.Unauthenticated {
                                // token invalid
				c.Abort()
				return
			}
                        // internal error
			c.Abort()
			return
		} else if !valid {
			c.Abort()
			return
		}

		c.Set("auth-info", claims)
	}
}
```
