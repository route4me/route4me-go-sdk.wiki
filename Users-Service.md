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
	// could not fetch users
	return
}
//do something with users, it's []User
```

### Validating Session

Check if session is valid.

```go
success, err := service.ValidateSession("GUID",memberID)
if err != nil {
	// session invalid, error making request
	return
}
if !success {
	// session invalid
	return
}
// session valid
```

### Authenticating
Authentication of a user with an email and password.

```go
session, err := service.Authenticate("email","password")
if err != nil {
	// auth unsuccessful
	return
}
if !session.Status {
	// session invalid
	return
}
//session valid
```

### Register an account
Registration of a new account.

```go
details := &AccountDetails {
	Plan: "enterprise",
	FirstName: "John",
	Password1: "pwd1",
	//...
}
plan, err := service.Register(details)
if err != nil {
	// registration unsuccessful, known error
	return
}
if !plan.Status {
	// registration failed, unknown error
	return
}
// do something with plan
```


You can look at service's [test file](https://github.com/route4me/route4me-go-sdk/blob/master/users/users_test.go) for more implementation details.
