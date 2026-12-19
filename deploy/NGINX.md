# 대민 페이지를 80번 포트로 누구나 보게 하기 (nginx)

`http://1.201.107.224` 로 열립니다. 80번에는 **대민 페이지 + 대민 API 3개**만 통과하고,
공무원용 API(`/api/admin/…`)·로그인·`/docs` 는 404 로 막힙니다. 백엔드 8000번은 지금처럼 등록된 IP 에만 열어 둡니다.

## 서버에서 한 번만 (bash, `sudo -i` 한 뒤)

한 줄씩 칩니다.
```bash
cd /opt/mobile-frontend
git pull
apt-get update
apt-get install -y nginx
cp deploy/nginx-public.conf /etc/nginx/sites-available/public
ln -sf /etc/nginx/sites-available/public /etc/nginx/sites-enabled/public
rm -f /etc/nginx/sites-enabled/default
nginx -t
systemctl reload nginx
ufw allow 80/tcp
```
- `nginx -t` 에서 `syntax is ok` / `test is successful` 이 나와야 합니다.
- `ufw` 가 꺼져 있으면(`Status: inactive`) 마지막 줄은 해도 되고 안 해도 됩니다.

## 가비아 콘솔
보안그룹 → 인바운드 규칙에 **TCP 80, 출발지 0.0.0.0/0** 추가. (8000 규칙은 그대로)

## 확인
| 주소 | 결과 |
|---|---|
| `http://1.201.107.224/` | 대민 페이지 |
| `http://1.201.107.224/api/festivals` | 축제 목록 JSON |
| `http://1.201.107.224/api/admin/violations` | 404 (막힘, 정상) |
| `http://1.201.107.224/docs` | 404 (막힘, 정상) |

## 페이지를 고친 뒤
`cd /opt/mobile-frontend && git pull` 만 하면 됩니다. nginx·백엔드 재시작 필요 없음.

## 카카오맵
카카오 developers 의 JavaScript SDK(Web) 도메인에 `http://1.201.107.224` 를 추가해야 이 주소에서 지도가 뜹니다.
