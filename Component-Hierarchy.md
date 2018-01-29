# React Component Hierarchy

## Functional Component Hierarchy

- Root
  - Login Page
  - Signup Page
  - App
    - NavBar
    - MainPage
      - Home Page
      - Account Page
      - Trade Page
    - Footer
## NavBar

- NavBar
  - Components
    - `SessionButtionContainer` + `SessionButton`
      - State:`session`
## Session
  - Login
    - `SessionFormContainer` + `SessionForm`
      - `/#/login`
  - Signup
    - UserFormContainer + UserForm
      - `/#/signup`
  - State: errors.login
## Home Page
  - Main Content
    - Chart + ChartContainer
  - Side Bar
    - StockIndexContainer + StockIndex
    - WatchListIndexContainer + WatchListIndex
## Account Page

- PortfolioContainer 

- AccountFormContainer

## Trade Page

Note: All other components are rendered inside of `MainPage`

