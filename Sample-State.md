```
{  
  entities: {  
    companies: {  
      1: {  
        id: 1,
        name: "Netflix",
        symbol: "NFLX",
        market_price: 283.20,
        share_amounts: 10,
      },
      2: {  
        id: 2,
        name: "Alphabet",
        symbol: "GOOG",
        market_price: 1018.90,
        share_amounts: 18,
      },
      3: {  
        id: 3,
        name: "Amazon",
        symbol: "AMZN",
        market_price: 1413.00,
        share_amounts: 30,
      },
    },
    user: {
      id: 1,
      username: "zion",
      email: "zion@gmail.com",
      phone_number: "555-555-5555",
      img_url: "https://cdn.pixabay.com/photo/2013/12/29/03/47/hawk-234999_960_720.jpg",
      portfolio_value: 3164.62,
      cash_value: 281.25,
      stocks: { 
        1: 10, 
        3: 30,
        2: 18, 
      },
      companies_watching: [16, 214, 417, 513, 629, 828, 1236, 1522, 2335]
    }
    newsPosts: {
      1: {
        id: 1,
        publisher: "New York Times",
        title: "Equifax’s Maddening Unaccountability",
        body: "I don’t doubt the company regrets what happened. But I don’t think it cares that much either.",
        publish_date: "09/11/2017",
        img_url: "https://static01.nyt.com/images/2017/09/12/opinion/12zeynepWeb/12zeynepWeb-master768.jpg",
        url_source: "https://www.nytimes.com/2017/09/11/opinion/equifax-accountability-security.html?rref=collection%2Ftimestopic%2FFinances&action=click&contentCollection=timestopics&region=stream&module=stream_unit&version=latest&contentPlacement=10&pgtype=collection"
      },
      2: {
        id: 2,
        publisher: "Forbes",
        title: "GOP Tax Bill Is The End Of All Economic Sanity In Washington",
        body: "There's no economic justification whatsoever for a tax cut at this time. U.S. GDP is growing, unemployment is close to 4 percent (below what is commonly considered "full employment"), corporate profits are at record levels and stock markets are soaring. It makes no sense to add any federal government-induced stimulus to all this private sector-caused economic activity, let alone a tax cut as big as this one.",
        publish_date: "11/19/2017",
        img_url: "https://specials-images.forbesimg.com/imageserve/755b1102fbda407a886cfc10383ad6bf/960x0.jpg?fit=scale",
        url_source: "https://www.forbes.com/sites/stancollender/2017/11/19/gop-tax-bill-is-the-end-of-all-economic-sanity-in-washington/"
      }
    }
  },
  ui: {
    loading: true/false,
    company: 16,
  },
  errors: {
    login: ["Incorrect username/password combination."],
    tradeForm: ["You don't have enough buying power to make the purchase."],
    tradeForm: ["You don't have that many shares to sell."],
  },
  session: {
    currentUser: {
      id: 1
    }
  }
}
```