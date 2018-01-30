# React Component Hierarchy

## Functional Component Hierarchy

- `Root`
  - `Login Page`
  - `Signup Page`
  - `App`
    - `NavBar`
    - `MainPage`
      - `Home Page`
      - `Account Page`
      - `Trade Page`
    - `Footer`
## NavBar

- NavBar
  - Components
    - `SessionButtionContainer` + `SessionButton`
  - State:`session`
## Session
  - `Login`
    - Components:
      - `SessionFormContainer` + `SessionForm`
    - Route: /#/login
    - State: errors.login
  - `Signup`
    - Components:
      - `UserFormContainer` + `UserForm`
    - Route: /#/signup
    - State: errors.login
## Home Page
  - Main Content
    - Components:
      - Chart + ChartContainer
  - Side Bar
    - Components:
      - `StockIndexContainer` + `StockIndex`
      - `WatchListIndexContainer` + `WatchListIndex`
## Account Page
  - `PortfolioContainer` + `Portfolio`
    - Components:
      - `Chart`
    - State: `session`
  - ~PortfolioContainer~

  - ~AccountFormContainer~

## Trade Page
  - `MainContent`
    - Components:
      - `ChartContainer`+`Chart`
      - `CompanyInfoContainer`+`CompanyInfo`
  - ~`SideBar`~

Note: All other components are rendered inside of `MainPage`

