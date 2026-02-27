# PersonaVerse - Vercel Deployment Ready

This is a Vercel-optimized version of PersonaVerse with admin dashboard.

## Quick Deploy

### Option 1: Vercel Web Interface (Easiest)
1. Go to https://vercel.com
2. Sign up/login with GitHub
3. Click "Add New Project"
4. Import this repository
5. Click "Deploy"
6. Done! Vercel handles everything automatically

### Option 2: Vercel CLI
```bash
npm i -g vercel
vercel --prod
```

## Features
- Full PersonaVerse website
- Admin dashboard at `/admin/login`
- Demo credentials: `admin@personaverse.space` / `admin123`
- Automatic SSL/HTTPS
- Global CDN
- Zero-config deployment

## Custom Domain
After deployment:
1. Go to Project Settings → Domains
2. Add `personaverse.space`
3. Follow Vercel's DNS instructions
4. SSL certificate is automatic

## Environment Variables (Optional)
If you need backend integration later:
- `NEXT_PUBLIC_API_URL` - Your API endpoint
- `NEXT_PUBLIC_ANALYTICS_ID` - Analytics ID

## Admin Dashboard
Access at: `https://your-domain.vercel.app/admin/login`

Built-in demo account:
- Email: `admin@personaverse.space`
- Password: `admin123`

## Support
For issues, check Vercel docs: https://vercel.com/docs
