# Checkpoints
No weights or scalers are distributed. Historical notebooks write checkpoints and scalers to the working directory, sometimes reusing filenames across experiments. Keep separate backups for each run and verify architecture and scaler compatibility. Only load trusted checkpoints and pickle/joblib files.
