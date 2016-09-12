Docker and docker-compose make the app very easy to run locally.
The process is as follows:

1) Clone the repo:
```
git clone https://github.com/YACS-RCOS/yacs.git
```

2) Install docker-compose
```
brew install docker-compose
``` 
```
sudo apt-get install docker-compose
```

You get the idea.

3) Start the app!
```
cd <path-to-yacs>
docker-compose build && docker-compose up
```

And you're up and running!