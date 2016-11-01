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
import (
	"github.com/route4me/route4me-go-sdk"
	"github.com/route4me/route4me-go-sdk/users"
)

func main() {
	client := route4me.NewClient("your-api-key")
	service := &users.Service{Client: client}
	users, err := service.GetSubusers()
	if err != nil {
		// could not fetch users
		return
	}
	//do something with users, it's []*Member
}
```

### Get User by ID
```go
import (
	"github.com/route4me/route4me-go-sdk"
	"github.com/route4me/route4me-go-sdk/users"
)

func main() {
	client := route4me.NewClient("your-api-key")
	service := &users.Service{Client: client}
	users, err := service.GetUserByID(id)
	if err != nil {
		// could not fetch a user
		return
	}
	//do something with the user, it's *Member
}
```

### Validating Session

Check if session is valid.

```go
import (
	"github.com/route4me/route4me-go-sdk"
	"github.com/route4me/route4me-go-sdk/users"
)

func main() {
	client := route4me.NewClient("your-api-key")
	service := &users.Service{Client: client}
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
}
```

### Authenticating
Authentication of a user with an email and password.

```go
import (
	"github.com/route4me/route4me-go-sdk"
	"github.com/route4me/route4me-go-sdk/users"
)

func main() {
	client := route4me.NewClient("your-api-key")
	service := &users.Service{Client: client}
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
}
```

### Register an account
Registration of a new account.

```go
import (
	"github.com/route4me/route4me-go-sdk"
	"github.com/route4me/route4me-go-sdk/users"
)

func main() {
	client := route4me.NewClient("your-api-key")
	service := &users.Service{Client: client}
	account, err := service.Register(&MemberBase{
		FirstName:            "John",
		LastName:             "Example",
		Email:                "newdispatcher+something@gmail.com",
		Type:                 SubAccountDispatcher,
		Password:             "123",
		HideRouteAddresses:   true,
		HideVisitedAddresses: true,
	})
	if err != nil {
		//error occured
	}
	//do something with member/account
}
```

### Edit an account


```go
import (
	"github.com/route4me/route4me-go-sdk"
	"github.com/route4me/route4me-go-sdk/users"
)

func main() {
	client := route4me.NewClient("your-api-key")
	service := &users.Service{Client: client}
	//fetch users to edit later
	users, err := service.GetSubusers()
	if err != nil {
		//could not get users
	}
	//get the last one
	user := users[len(users)-1]
	//change the phone number
	user.Phone = "123452"
	//call "edit"
	member, err := service.Edit(user)
	if err != nil {
		//editing failed
	}
}
```

### Deleting an account

Remove an existing user from a member's account.

```go
package test

import (
	"github.com/route4me/route4me-go-sdk"
	"github.com/route4me/route4me-go-sdk/users"
)

func main() {
	client := route4me.NewClient("your-api-key")
	service := &users.Service{Client: client}

	users, err := service.GetSubusers()
	if err != nil {
		//could not get users
	}
	//get the last one
	user := users[len(users)-1]

	resp, err := service.Delete(user.ID)
	if err != nil {
		//handle error
	}
	if !resp.Status {
		//something undefined went wrong
	}
}
```

You can look at service's [test file](https://github.com/route4me/route4me-go-sdk/blob/master/users/users_test.go) for more implementation details.
