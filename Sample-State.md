```js
{
entities: {
  users: {
    1: {
      id: 1,
      email: 'someuser@email.com`,
      first_name: 'Bobby',
      last_name: 'Tables'
      }
  },
  coins: {
    1: {
      id: 1,
      symbol: 'BTC',
      name: 'Bitcoin',
      market_cap: 180000000000,
      description: 'Worlds first crypto'
    }
  },
  prices: {
    1: {
      coin_id: 1,
      open: 10000,
      close: 10100,
      high: 10250,
      low: 9950,
      price_date: 'Sun Dec 17 1995 03:24:00 GMT-0800 (Pacific Standard Time)'
    }
  }
  following: {
    1: {
      coin_id: 1,
      user_id: 1
    }
  }
}
```