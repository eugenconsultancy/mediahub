#### ABOUT THE PROJECT
1. media sharing platform that has role based access
    - teacher role -> manage assigned student content
    - student role -> manage assigned student content - media uploads
    -admin role - overseeing all content and managing the platform
## tools of use
-django
- python libraries (ready made snippet for a specific job. i.e bootstrap which is front  end lib)
    -pillow: allow media trasactions in python frameworks(absolute url, )
    -cloudinary : media storage and url access generation (url -> save to db for an upload)
    - python-decouple : media tasks

## Apps in projects
- accounts : handles authentication and authorization (signup, login , forget password)
- media_assets : uploads tasks, displays , updates

### steps
-install the libraries :
pip install libraryname
pip install -r requirements.txt
- create our apps
    - register our apps
    -register cloudinary (give cloudinary config)
    -register a custom authentication process
    -emails registery
    -