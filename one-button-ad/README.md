# One Button Ad

Website Next.js tối giản chỉ có một nút mở URL quảng cáo.

## Chạy local

```bash
npm install
npm run dev
```

Mở `http://localhost:3000`.

## Deploy Vercel bằng Termux

```bash
pkg update -y
pkg install nodejs unzip -y
unzip one-button-ad.zip
cd one-button-ad
npm install
npx vercel --prod
```

Hoặc đẩy thư mục lên GitHub rồi Import Project trong Vercel.
