commands to install cloudflared:

get binary:
wget https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-arm64

change name:
mv cloudflared-linux-arm64 cloudflared
sudo mv cloudflared /usr/local/bin/

make executable:
chmod +x cloudflared

move to system path:
sudo mv cloudflared /usr/local/bin/
