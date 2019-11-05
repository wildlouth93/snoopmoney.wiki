{
  entitites: {
    users: {
      id: 1, 
      username: 'wildlouth93',
      
    },
    companies: {
      id: 1, 
      company_name: 'Facebook', 
      symbol: 'FB',
      price: 193.80,
      about: 'Facebook, Inc. engages in the development of social media applications..'
      CEO: 'Mark Zuckerberg',
      Employees: 35,587,
      Founded: 2004, 
      portfolio_id: 1, 
      collection_id: 1, 
      watchlist_id: 1
    }
    watchlists: {
      id: 1, 
      companies_list: [1, 2, 3, 4],
      user_id: 1
    }
    collections: {
      id: 1, 
      name: '100 Most Popular',
      companies_list: [1,11,13,18]
    }
    newsitems: {
      id: 1, 
      title: "Why did Facebook 'Rebrand' Facebook?",
      author: 'Elizabeth Balboa',
      body: 'Facebook announced a new logo Monday to differentiate the parent company...",
      company_id: 1
    }
    portfolios: {
      id: 1,
      companies_list: [2,7,12,14],
      user_id: 1
    }
  }
}