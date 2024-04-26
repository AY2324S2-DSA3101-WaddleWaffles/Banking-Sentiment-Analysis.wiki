On this page, we discuss our approach to using MongoDB as our cloud database and explain the rationale behind using it.

# MongoDB Atlas for Cloud-Based Database Storage
<div align="center"> 
<img src="https://gcdnb.pbrd.co/images/7ZXS47sUwWgj.png?o=1" alt="MongoDB Banner" width="800"> 
</div>
We have chosen MongoDB Atlas as our cloud-based NoSQL database solution for storing large amounts of review data. This decision was driven by several key factors, including its scalability and performance capabilities.

## Why MongoDB Atlas?

MongoDB Atlas offers several advantages over storing data locally, particularly when dealing with large and spontaneous data influxes. Here are some reasons why we opted for MongoDB Atlas:

### Scalability

One of the primary reasons for choosing MongoDB Atlas is its exceptional scalability. Unlike traditional local storage solutions, MongoDB Atlas allows our database to expand to accommodate increased data volumes and processing demands (Ermakov, 2023). This scalability ensures that our database can grow alongside our needs without compromising performance.

### Performance

In addition to scalability, MongoDB Atlas also delivers high performance, even as the number of reviews continues to grow. Its architecture is optimised for handling large datasets efficiently, ensuring that our application remains responsive and reliable even under heavy load.

## Database Schema

Our database schema is structured to efficiently manage the review data we collect. Here's an overview of our database collections and their respective remarks:

### `appstoremisc` Collection

- **app_ids**/**apps**: Metadata used for scraping specific bank application reviews in the appstore.
- **datetime**: The datetime of the latest appstore review scraped. This is used to track unscraped reviews in preceding scraping processes.

### `playstoremisc` Collection

- **apps**/**token**: Metadata used for scraping specific bank application reviews in the playstore.
- **datetime**: The datetime of the latest playstore review scraped. This is used to track unscraped reviews in preceding scraping processes.

### `reviews` Collection

- **banks**: List of banks that have application reviews scraped.
- **responses**: All the reviews that were collected and modelled.

### `sample` Collection

- **banks**: List of banks that have reviews in the sample data.
- **responses**: Sample data utilised by Frontend while Backend was under development.

## Conclusion

MongoDB Atlas provides the scalability and performance required to effectively manage our large and dynamic review data. Its cloud-based architecture ensures that our database can adapt to our evolving needs, making it the ideal choice for our storage solution.


## References
Ermakov, D. (2024, April 3). [Cloud-based vs Traditional databases: which one should you choose?](https://wearebrain.com/blog/cloud-based-vs-traditional-databases-comparison) WeAreBrain.