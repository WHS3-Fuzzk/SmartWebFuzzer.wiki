# 웹 기반 모니터링
## 1. Flower 설치
```sh
pip install flower
```
## 2. Flower 실행
```sh
cd src/
celery -A fuzzing_scheduler.fuzzing_scheduler flower
```

## 3. Flower 접속
브라우저에서 http://localhost:5555 접속

<img width="1728" alt="image" src="https://github.com/user-attachments/assets/cb8e6702-cd22-420d-a37f-f54a87aa9282" />
