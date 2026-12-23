Name: Sreejan Cheela,
Roll Number: 260150020

**OVERVIEW:**
This project predicts the Elo ratings of white and black in a chess game based on their moves and details.
- Features: game length, time control, opening, castling, captures, checks, piece usage, and the move number of each player's first queen move, and blunder features (material lost and pieces left hanging), found by replaying each game with the `chess` library.
- Model: XGBoost, trained separately for White and Black with 5-fold cross-validation and MAE as the objective. Test predictions are the average of the 5 fold models.
- Result: CV MAE of 183.2 and a public Kaggle score of 186.
