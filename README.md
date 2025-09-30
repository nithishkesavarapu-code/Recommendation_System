# AMBRIX Recommendation System

This project implements a **content-based recommendation system** for the **AMBRIX lifestyle network**, aimed at recommending the **top 3 posts** to each user.

---

## 📂 Project Files

- **Users.csv**: Contains user data (`user_id`, `age`, `gender`, `top_3_interests`, `past_engagement_score`).
- **Posts.csv**: Contains post data (`post_id`, `creator_id`, `content_type`, `tags`).
- **Engagements.csv**: Records user interactions with posts (1 = positive interaction, 0 = no interaction).
- **AMBRIX.ipynb**: Jupyter Notebook containing the Python code for the recommendation system.
- **recommended_posts.csv**: Output file containing the top 3 recommended posts for each user and their corresponding similarity scores.

---

## ⚙️ Methodology

The system uses a **content-based filtering approach** to generate recommendations.  

1. **Data Preparation**  
   - Load and preprocess data from CSV files.  
   - Apply one-hot encoding to categorical features.  
   - Vectorize text-based interests and tags using **TF-IDF**.  

2. **Feature Combination**  
   - Combine user and post features into a single feature matrix.  

3. **Similarity Calculation**  
   - Use **Cosine Similarity** to measure similarity between each user and every post.  

4. **Recommendation Generation**  
   - Exclude posts the user has already engaged with.  
   - Recommend the **top 3 posts** with the highest cosine similarity scores.  

---

## 🚀 How to Run the Notebook

1. Place all three CSV files (**Users.csv**, **Posts.csv**, **Engagements.csv**) in the same directory as **AMBRIX.ipynb**.  
2. Open **AMBRIX.ipynb** in **Jupyter Notebook** or **Google Colab**.  
3. Run all cells sequentially.  
4. The output file **recommended_posts.csv** will be generated in the same directory, and a sample of the recommendations will also be printed to the console.  

---

## ✅ Output

- **recommended_posts.csv** → Contains the top 3 recommended posts for each user along with their similarity scores.  

---
