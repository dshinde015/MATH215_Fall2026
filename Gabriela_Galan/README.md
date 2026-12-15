# Book Recommendation System
**Author:** Gabriela Galan  
**Course:** MATH 215 - Fall 2026

## Overview
This project is an interactive book recommendation system. Users can enter 3 book titles, and the system will use a dictionary and algorithm to recommend 5 books based on those 3 entered.

## Folder Contents
* `Galan_Book_rec_Final.ipynb` – Main Jupyter Notebook containing the data processing, recommendation algorithm, and interactive chatbot.
* `books_dataset.csv` – Dataset that the Book inventory uses and recommendation system uses.
* `Galan_Final_WriteUp_Math215.pdf` – Final project write-up detailing the math, code, challenges, AI usage, and resources used.

## How to Run the Code
1. `Galan_Book_rec_Final.ipynb` and `books_dataset.csv` should be in the same directory (`Gabriela_Galan/`).
2. Make sure to install numpy and pandas:
   ```
   pip install numpy pandas
   ```
4. Open `Galan_Book_rec_Final.ipynb` in Jupyter Notebook.
6. Run all cells from top to bottom (**Kernel -> Restart & Run All**).

## Interactive Chatbot Instructions
The final cell launches an interactive chat prompt where you can test the recommendation system:
* **Follow the prompts:** Enter 3 book titles when prompted
* **Sample inputs to try:**
  * Type `'ideas'` to view random book options from the dataset inventory.
  * Type `'Red'`, then enter `'n'` to browse matching titles in the inventory (you can copy and paste any returned title directly into the prompt).
  * Type `'harry potter'` to search and select titles from the series.
* **How to exit:** Use Jupyter Notebook's **Interrupt / Stop** button to end mid-session
