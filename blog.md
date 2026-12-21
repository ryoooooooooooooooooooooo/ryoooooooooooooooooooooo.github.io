Blogs 
===================
# ブログはじめました
どうもしがない大学生です。遊び半分でブログを始めてみました。プロフィールは日本語ではなく、英語で書いてありますが、日本語のプロフィールページも時間があれば作りたいと思います。現在主はプログラミングや自宅サーバー(homelab)が好きで情報系の学部になんとなく進学して早2年が経っています。自分は母国語の日本語だけではなく、英語も日常会話、少しテクニカルな議論であればいけます。しかし、最近英語を話す機会が少なくなってきていて英語力の低下が深刻化しております。なので、vrchatで海外の人と交流したりしています。  
Dec 10 of 2026
# Kopi(Coffee in Singrish I guess....)
最近シンガポールの人たちと交流する機会があり
Dec 11 of 2026
# how to install ms office in arch linux using winapps
I recently decided to install debian gnu/linux in my windows 11 laptop because windows is just sucks.
## Step 1  
clone github repository(https://github.com/winapps-org/winapps.git)
```bash
git clone https://github.com/winapps-org/winapps.git or (git@github.com:winapps-org/winapps.git in ssh)
cd winapps
```
## Step 2
* install freerdp(which is kind of like a remote desktop program) and docker
```bash
sudo pacman -S freerdp docker docker-compose git
``` 
* enable docker in systemctl
``` bash
sudo systemctl enable --now docker 
```


