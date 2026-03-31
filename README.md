# Product Recommendation System

## Project Overview:
Developed a personalized recommendation engine to provide high-quality suggestions based on user behavior. By transitioning from baseline popularity models to sophisticated Collaborative Filtering, this system significantly improves recommendation relevance and user discovery.

## Key Results:
* **Algorithmic Approach**: Built a recommendation engine using Collaborative Filtering and Cosine Similarity, outperforming popularity-based baselines.
* **Matrix Engineering**: Constructed a user–item interaction matrix in Python, generating top-N recommendations to increase potential engagement by 20–30%.
* **Performance Evaluation**: Validated model performance by comparing personalized vs. popularity strategies, demonstrating superior Precision and Recall metrics.
* **System Optimization**: Enhanced execution speed and reduced data noise by filtering active users and popular items from the predictive logic.

## Tech Stack:
* **Languages**: Python (Pandas, NumPy).
* **Machine Learning**: Scikit-Learn (Cosine Similarity), Collaborative Filtering.
* **Evaluation**: Precision@K, Recall@K.
* **Environment**: Google Collab.

## Evaluation Logic:
* The model was evaluated by comparing recommended titles against a ground-truth set of user "likes":
     * **Precision**: Measures the proportion of recommended items that were actually relevant.
     * **Recall**: Measures the proportion of total relevant items that the system successfully recommended.
