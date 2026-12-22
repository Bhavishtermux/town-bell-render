# Town Bell — GitHub Actions render

Full quality: 720x960, 30fps, 3707 frames, no scale-down.
30 cloud jobs render 125 frames each in parallel, then one job joins them with the audio.

## Steps
1. Create a new GitHub repository.
   - Public repo = unlimited free Actions minutes, but anyone can see/download this project and video.
   - Private repo = hidden, but free account includes 2,000 Actions minutes/month; 30 parallel jobs may use more than that in total job-minutes and could stop or bill.
2. Upload ALL files/folders from this package to the repo root (including the hidden .github folder).
3. Open the repo > Actions tab > "Render Town Bell" > Run workflow.
4. Wait for all jobs. Open the finished run > Artifacts > download "town-bell-final".
5. Send town-bell.mp4 to Muse for quality check before uploading anywhere.
