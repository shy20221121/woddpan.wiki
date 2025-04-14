cd docker

git checkout main

git pull origin main

如果遇到冲突

![image](https://github.com/user-attachments/assets/9174750c-6c19-4027-98cd-d04cc5fe0210)

解决方法：
放弃本地修改，直接覆盖

git reset --hard

git pull origin main

docker compose down

docker compose up -d