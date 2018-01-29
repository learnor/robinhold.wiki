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
## Session and User Form
  - Login
    - SessionFormContainer + SessionForm
  - Signup
    - UserFormContainer + UserForm
 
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

