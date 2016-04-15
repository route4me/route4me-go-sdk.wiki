Users service let's you see all users on your account.

## Creating Service

```go
import (
	"github.com/route4me/route4me-go-sdk"
	"github.com/route4me/route4me-go-sdk/users"
)

func main() {
	client := route4me.NewClient("your-api-key")
	service := &users.Service{Client: client}
}
```

## Endpoints

### Getting users
```go
users, err := service.GetUsers()
if err != nil {
	t.Error(err)
}
//do something with users, it's []User
```

You can look at service's [test file](https://github.com/route4me/route4me-go-sdk/blob/master/users/users_test.go) for more implementation details.
