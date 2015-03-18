An example of inserting and selecting an embedded structs: 

```go
package main

import (
	"fmt"
	"log"
	"time"

	sql "github.com/aodin/aspect"
	"github.com/aodin/aspect/sqlite3"
)

type ID struct {
	ID int64 `db:"id,omitempty" json:"id"`
}

func (id ID) Exists() bool {
	return id.ID != 0
}

type Name struct {
	Name      string `db:"-" json:"name"`
	FirstName string `db:"first_name" json:"first_name"`
	LastName  string `db:"last_name" json:"last_name"`
}

func (name *Name) FullName() string {
	if name.Name == "" {
		name.Name = fmt.Sprintf("%s %s", name.FirstName, name.LastName)
	}
	return name.Name
}

type Timestamp struct {
	CreatedAt time.Time `db:"created_at,omitempty" json:"created_at"`
	UpdatedAt time.Time `db:"updated_at,omitempty" json:"updated_at"`
}

func (ts Timestamp) Updated() bool {
	return !ts.UpdatedAt.Equal(ts.CreatedAt)
}

func (ts Timestamp) Age() time.Duration {
	return time.Now().Sub(ts.CreatedAt)
}

func (ts Timestamp) UpdatedLast() time.Duration {
	return time.Now().Sub(ts.UpdatedAt)
}

type User struct {
	ID
	Name
	Timestamp
}

func (user User) String() string {
	return user.FullName()
}

func NewUser(first, last string) User {
	return User{Name: Name{FirstName: first, LastName: last}}
}

var Users = sql.Table("users",
	sql.Column("id", sql.Integer{PrimaryKey: true, Autoincrement: true}),
	sql.Column("first_name", sql.String{NotNull: true}),
	sql.Column("last_name", sql.String{NotNull: true}),
	sql.Column(
		"created_at",
		sqlite3.Datetime{NotNull: true, Default: sqlite3.CurrentTimestamp},
	),
	sql.Column(
		"updated_at",
		sqlite3.Datetime{NotNull: true, Default: sqlite3.CurrentTimestamp},
	),
)

func main() {
	conn, err := sql.Connect("sqlite3", ":memory:")
	if err != nil {
		log.Panic(err)
	}

	conn.MustExecute(Users.Create())

	user := NewUser("Test", "User")
	log.Println("Exists?", user.Exists())

	conn.MustExecute(Users.Insert().Values(user))

	var selected User
	conn.MustQueryOne(Users.Select(), &selected)
	log.Println("Name?", selected)
	log.Println("Exists?", selected.Exists())
	log.Println("Age?", selected.Age(), "Updated?", selected.Updated())
}
```