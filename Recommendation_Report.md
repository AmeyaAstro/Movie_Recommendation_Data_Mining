# Movie Recommendation System Report

## 1. Introduction
Movie recommendation systems are crucial in today's digital landscape for helping users discover relevant content amidst vast catalogs. This project implements three fundamental recommendation approaches: user-based collaborative filtering, item-based collaborative filtering, and a graph-based Pixie-inspired algorithm. Each method offers unique advantages and addresses different aspects of the recommendation challenge, from personalized suggestions to content discovery.

## 2. Dataset Description
The MovieLens 100K dataset contains:
- **100,000 ratings** from 943 users on 1,682 movies
- **Rating scale**: 1-5 stars
- **Time period**: Ratings collected between September 1997 and April 1998
- **User demographics**: Age, gender, occupation, and zip code
- **Movie metadata**: Titles and release dates

### Preprocessing Steps:
- Converted UNIX timestamps to datetime format
- Merged ratings with movie titles for readability
- Checked for missing values (only 1 in release dates)
- Created user-item matrix for collaborative filtering
- Built bipartite graph for random walk algorithms

## 3. Methodology

### User-Based Collaborative Filtering
This approach finds users with similar rating patterns and recommends movies that these similar users enjoyed. We used cosine similarity to measure user similarity and weighted averages from top-10 similar users to generate recommendations.

### Item-Based Collaborative Filtering
This method identifies movies similar to a given movie based on user rating patterns. We computed item-item similarities using cosine similarity on the transposed user-item matrix, enabling "movies like this" recommendations.

### Random-Walk-Based Pixie Algorithm
The graph-based approach constructs a bipartite network of users and movies, then performs random walks to discover connected content. This method excels at finding serendipitous recommendations through network exploration rather than direct similarity.

## 4. Implementation Details

### Graph Construction
We built an adjacency list representation where:
- Users connect to movies they rated
- Movies connect to users who rated them
- Implemented bidirectional connections for undirected graph traversal

### Random Walk Execution
The weighted random walk algorithm:
- Starts from user or movie nodes
- Randomly traverses connected nodes for specified walk length
- Tracks movie node visits as recommendation scores
- Includes fallback to popular movies if no visits occur

### Function Design
All recommendation functions return ranked DataFrames with clear movie titles, making results interpretable and user-friendly.

## 5. Results and Evaluation

### Example Outputs:
- **User-based**: Successfully generated personalized recommendations for different users
- **Item-based**: Found semantically similar movies (e.g., "Toy Story" recommended other popular family films)
- **Graph-based**: Produced diverse recommendations exploring network connections

### Method Comparison:
- **User-based**: Best for personalized recommendations but suffers from cold-start problem
- **Item-based**: Stable and interpretable but limited to existing item relationships
- **Graph-based**: Excellent for discovery and handles sparse data well

### Limitations:
- No formal evaluation metrics (precision, recall)
- Limited to explicit ratings data
- Graph walks can be computationally intensive for large networks

## 6. Conclusion

### Key Takeaways:
This project demonstrates that different recommendation approaches serve complementary purposes. User-based filtering provides personalization, item-based filtering offers reliability, and graph-based methods enable discovery. The combination of these techniques can create robust hybrid recommendation systems.

### Potential Improvements:
- Implement hybrid models combining all three approaches
- Add content-based features (genres, descriptions)
- Incorporate temporal aspects of user preferences
- Add evaluation metrics and cross-validation

### Real-World Applications:
These methods are directly applicable to streaming platforms, e-commerce sites, news aggregators, and any domain requiring personalized content discovery. The graph-based approach particularly benefits large-scale systems with complex user-item interactions.