**DEPRECATED BY [#6](https://github.com/park-junha/PlanForGrad/issues/6)**

You do not need to setup a local database anymore for testing.

You will need to setup a mysql database on your local machine in order to test the web app. To do that, you will need to install `mysql` onto your machine.

## Installation
### Ubuntu / Debian
`sudo apt-get update && sudo apt-get install mysql`
### macOS
Use Homebrew to install:
1. `brew install mysql`
2. `brew tap homebrew/services` to install brew services
3. `brew services start mysql` to start MySQL with brew services

If you don't have it, use `ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"` to install it.

## Setting up your database (on your local machine)
### Create database
1. Access your local mysql with `mysql -u root`. Your username will be root by default and have no password.
2. When you see the command line prompt, run `CREATE DATABASE PlanToGrad;`
3. Logout with Ctrl+D
### Setup database
1. Navigate to the `setup/` directory of the repository. If you are in the top directory, run `cd setup`
2. Run `mysql -u root < schema.sql`
3. Run `mysql -u root < data.sql`