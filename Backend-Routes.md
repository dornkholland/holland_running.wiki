Here we will list the back end API routes required for the features of this web application.

## User Routes

- POST /api/auth/signup
    - signup user
- POST /api/auth/login
    - login user
- GET /api/auth/logout
    - logout user
- GET /api/auth
    - restore user

## Video Routes
- POST /api/videos/
    - posts a video by website owner
- GET /api/videos/
    - gets all videos
- DELETE /api/videos/<video_id>
    - removes video with video_id pk from database
- UPDATE /api/videos/<video_id>
    - updates video with video_id pk in database

## Class Routes
- POST /api/classes/