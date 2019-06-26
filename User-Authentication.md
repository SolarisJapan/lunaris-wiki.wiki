# User Authentication

Since the basic idea for most user authentications is basically the same, we can set up a basic login flow for most apps.

:fire: **_In all code examples, don't forget to replace `YourApp` and `your_app` with the name of your app!_** :fire:

## Accounts User schema and context

`Accounts` will be the context responsible for interactions with user authentication. We will be using `Comeonin` with `Argon2` as hashing algorithm. The basic `User` schema is quite simple:

```elixir
defmodule YourApp.Accounts.User do
  use Ecto.Schema
  import Ecto.Changeset

  alias YourApp.Encryption

  schema "users" do
    field(:name, :string)
    field(:password, :string, virtual: true)
    field(:password_hash, :string)

    timestamps()
  end

  @doc false
  def changeset(%__MODULE__{} = user, %{password: _} = attrs) do
    user
    |> cast(attrs, [:name, :password])
    |> validate_required([:name, :password])
    |> put_password_hash()
    |> unique_constraint(:name, message: "Name is already taken")
  end

  def changeset(%__MODULE__{} = user, attrs) do
    user
    |> cast(attrs, [:name, :password_hash])
    |> validate_required([:name, :password_hash])
    |> unique_constraint(:name)
  end

  defp put_password_hash(changeset) do
    case changeset do
      %Ecto.Changeset{valid?: true, changes: %{password: password}} ->
        put_change(changeset, :password_hash, Encryption.hash(password))

      _ ->
        changeset
    end
  end
end
```

In `Accounts` we want some basic functions to be able to create and update our user accordingly.

```elixir
defmodule YourApp.Accounts do
  def create_user(args)

  def validate_password(user, password)

  def get_user_by_name(name)

  # This might or might not be a good idea for your app
  def update_password(user, %{old_password: _, new_password: _})

  # ..
end
```


## What we need to do

### Dependencies

Add Comeonin and Argon2Elixir to `mix.exs` and run `mix deps.get`

```elixir
defp deps do
  [
    # ...
    {:comeonin, "~> 5.1"},
    {:argon2_elixir, "~> 2.0"}
  ]
```

### Create the Accounts context and User

Unless you want to use the phoenix scaffold when using `mix phx.gen.X`, it is probably easier to create the files yourself and add functions when you need them, instead of having to clean up unused functions in the scaffold.

Run `mix ecto.gen.migration create_users` and add this to the generated migration file in `priv/repo/migrations`

```elixir
def change do
  create table(:users) do
    add(:name, :string, null: false)

    add(:password_hash, :string, null: false)

    timestamps()
  end

  create(unique_index(:users, [:name]))
end
```

Add the basic schema, context outline and Encryption modules.

```
touch lib/your_app/accounts.ex && mkdir lib/your_app/accounts && touch lib/your_app/accounts/user.ex && touch lib/your_app/encryption.ex
```
```elixir
# lib/your_app/accounts/user.ex
defmodule YourApp.Accounts.User do
  use Ecto.Schema
  import Ecto.Changeset

  alias YourApp.Encryption

  schema "users" do
    field(:name, :string)
    field(:password, :string, virtual: true)
    field(:password_hash, :string)

    timestamps()
  end

  @doc false
  def changeset(%__MODULE__{} = user, %{password: _} = attrs) do
    user
    |> cast(attrs, [:name, :password])
    |> validate_required([:name, :password])
    |> put_password_hash()
    |> unique_constraint(:name, message: "Name is already taken")
  end

  def changeset(%__MODULE__{} = user, attrs) do
    user
    |> cast(attrs, [:name, :password_hash])
    |> validate_required([:name, :password_hash])
    |> unique_constraint(:name)
  end

  defp put_password_hash(changeset) do
    case changeset do
      %Ecto.Changeset{valid?: true, changes: %{password: password}} ->
        put_change(changeset, :password_hash, Encryption.hash(password))

      _ ->
        changeset
    end
  end
end
```
```elixir
# lib/your_app/accounts.ex
defmodule YourApp.Accounts do
  alias YourApp.{Accounts, Repo}

  @doc """
  Creates a user entry and creates the password hash.

  ## Examples

      iex> create_user(%{name: "Test User", password: "123password"})
      {:ok, %Accounts.User{}}

      iex> create_user(%{name: nil, password: nil})
      {:error, %Ecto.Changeset{}}
  """
  def create_user(args)

  @doc """
  Finds a user by name, returns the user or `nil`.

  ## Examples

      iex> get_user_by_name("Test User")
      %Accounts.User{}

      iex> get_user_by_name("Does not exist")
      nil
  """
  def get_user_by_name(name)

  @doc """
  Securely compares a users password and returns `true` or `false`.

  ## Examples

      iex> validate_password(%Accounts.User{password_hash: "hashed_pwd", "123Password"})
      true

      iex> validate_password(%Accounts.User{password_hash: "hashed_pwd", "WrongPassword"})
      false
  """
  def validate_password(user, password)
end
```
```elixir
defmodule YourApp.Encryption do
  @moduledoc false

  def hash(string),
    do: Argon2.hash_pwd_salt(string)

  def check_pass(user, pwd),
    do: Argon2.check_pass(user, pwd)
end
```

To implement the business logic for these functions, we are going to create the tests first.

### Accounts Test

Having factories for your tests will probably make things easier, but if you prefer you can also create test database entries in your test code.


```
# without factories
touch test/accounts_test.exs

# with factories
touch test/accounts_test.exs && mkdir /test/factories && touch test/factories/user_factory.ex && touch test/factories/factory.ex
```

### Factories _(You can skip this part if you do not want to use factories)_

Add the factories path to `elixir_paths/1` in `mix.exs`

```elixir
defp elixirc_paths(:test), do: ["lib", "test/support", "test/factories"]
```

We want to introduce a generic `Factory` to be usable as a DSL in our factories. We are basically building
a custom [ex_machina](https://github.com/thoughtbot/ex_machina/) here. The reason why we want to implement the factory ourselves is that is easier to customize our own code, instead of relying on the way other packages (like `ex_machina`) do it.

We will implement `insert!` and `sequence` as well as define the `__using__` macro:

```elixir
defmodule Factory do
  @moduledoc """
  A DSL to create factories.

  ## Usage

  Create a factory module and implement the build function

      defmodule MyFactory do
        use Factory

        def build(:my_thing, args) do
          %MyApp.MyThing{
            name: "A thing"
          }
        end
      end
  """

  defmacro __using__(_opts) do
    quote do
      alias YourApp.Repo

      import Factory, only: [sequence: 1]

      @doc false
      def build(factory_name) do
        raise(Factory.BuildNotImplementedError, factory_name)
      end

      defoverridable(build: 1)

      @doc false
      def build(factory_name, attributes),
        do: factory_name |> build() |> struct(attributes)

      @doc false
      def insert!(factory_name, attributes \\ []),
        do: factory_name |> build(attributes) |> Repo.insert!()
    end
  end

  defmodule BuildNotImplementedError do
    @moduledoc """
    Error raised when a `build/1` function is not implemented.
    """

    defexception [:message]

    def exception(factory_name) do
      message = """
      No build function defined for #{inspect(factory_name)}

      Please implement the function in your factory:

          def build(#{inspect(factory_name)}) do
            %MyApp.MyThing{
              name: "A thing"
            }
          end
      """

      %BuildNotImplementedError{message: message}
    end
  end

  @doc false
  def sequence(fun) when is_function(fun),
    do: System.unique_integer([:positive]) |> to_string() |> fun.()

  def sequence(argument) do
    raise(
      ArgumentError,
      "Factory.sequence/1 expects the argument to be a function, got #{inspect(argument)}"
    )
  end
end

```

Now we can build our user factory

```elixir
defmodule UserFactory do
  use Factory

  alias YourApp.{Accounts, Repo, Encryption}

  def build(:user) do
    %Accounts.User{
      password_hash: Encryption.hash("password123"),
      name: sequence(&"#{&1}-user")
    }
  end
end
```

And use it like this

```elixir
user = UserFactory.insert!(:user, %{name: "hello there"})
```

### The AccountsTest and Accounts.User

We want to test the 3 basic functions in `Accounts`: `create_user`, `get_user_by_name`, and `validate_password`

```elixir
defmodule YourApp.AccountsTest do
  use YourApp.DataCase

  describe "Accounts.create_user/1" do
    test "creates a user when given valid arguments"

    test "returns {:error, %Ecto.Changeset{}} when given invalid arguments"
  end

  describe "Accounts.get_user_by_name/1" do
    test "returns %Accounts.User{} when a user with that name exists"

    test "returns nil when no user with that name exists"
  end

  describe "Accounts.validate_password/2" do
    test "returns true if the password matches the password hash"

    test "returns false if the password does not match the password hash"
  end
end
```

If you are going with the factory and haven't set up the User schema yet, running these empty tests will already give us our first error message

```
== Compilation error in file test/factories/user_factory.ex ==
** (CompileError) test/factories/user_factory.ex:7: YourApp.Accounts.User.__struct__/1 is undefined, cannot expand struct YourApp.Accounts.User
    test/factories/user_factory.ex:6: (module)
```

This means we haven't implemented the user schema yet, but already used it in our factory. You can use the User schema described earlier. The test should now fail with the message `Not Implemented`.

```elixir
defmodule YourApp.AccountsTest do
  use YourApp.DataCase

  alias YourApp.Accounts

  describe "Accounts.create_user/1" do
    test "creates a user when given valid arguments" do
      valid_args = %{name: "Some new user", password: "123password"}
      assert {:ok, %Accounts.User{}} = Accounts.create_user(valid_args)
    end

    test "returns {:error, %Ecto.Changeset{}} when given invalid arguments" do
      assert {:error, %Ecto.Changeset{}} = Accounts.create_user(%{name: "Some new user"})
      assert {:error, %Ecto.Changeset{}} = Accounts.create_user(%{password: "123password"})
    end
  end

  describe "Accounts.get_user_by_name/1" do
    setup do
      %{user: UserFactory.insert!(:user)}
    end

    test "returns %Accounts.User{} when a user with that name exists", %{user: user} do
      assert user.id == Map.get(Accounts.get_user_by_name(user.name), :id)
    end

    test "returns nil when no user with that name exists", %{user: user} do
      assert is_nil(Accounts.get_user_by_name("#{user.name} - does not exist"))
    end
  end

  describe "Accounts.validate_password/2" do
    setup do
      password = "greatPassword"

      %{
        password: password,
        user: UserFactory.insert!(:user, %{password: password})
      }
    end

    test "returns true if the password matches the password hash", args do
      assert Accounts.validate_password(args.user, args.password)
    end

    test "returns false if the password does not match the password hash", args do
      refute Accounts.validate_password(args.user, "#{args.password} - is wrong")
    end
  end
end
```

All the tests should fail with an error message that the function we are trying to test is undefined or private!

## Implement Accounts

The implementation for `create_user` and `validate_user` is pretty straight_forward:

```elixir
# lib/accounts.ex

defmodule YourApp.Accounts do
  alias YourApp.{Accounts, Repo, Encryption}

  # ...

  def create_user(args) do
    %Accounts.User{}
    |> Accounts.User.changeset(args)
    |> Repo.insert()
  end

  # ...

  def validate_password(user, password) do
    case Encryption.check_pass(user, password) do
      {:ok, _} -> true
      {:error, _} -> false
    end
  end
end
```

For the implementation of `get_user_by_name`, we need an `Ecto.Query`. To separate concerns, queries should have their own modules.

```
touch lib/accounts/your_app/queries.ex
```

```elixir

```
