# Private Chapters

Personalized intimate role-play stories for couples.  
Static frontend prototype (ready for deployment).

## Current Features

- Homepage with clear value proposition
- Email signup (prototype – uses localStorage)
- One free story with fixed names
- Pricing page (Free / Pay-as-you-go / $9.99 monthly)
- Story library
- Login page (placeholder)
- Dark, mobile-friendly design

## How to Deploy (Public Link)

### Option 1: Vercel (Recommended – easiest)

1. Create a free account at [vercel.com](https://vercel.com)
2. Install Vercel CLI (optional) or just use the website
3. Drag and drop the entire `private-chapters` folder into Vercel, **or**
4. Connect a GitHub repo containing these files
5. Deploy → you get a public URL like `https://private-chapters.vercel.app`

### Option 2: Netlify

1. Go to [netlify.com](https://netlify.com) and sign up
2. Drag and drop the `private-chapters` folder onto the Netlify dashboard
3. Instant public URL

### Option 3: Cloudflare Pages

1. Go to [pages.cloudflare.com](https://pages.cloudflare.com)
2. Upload the folder or connect GitHub
3. Deploy

## Local Development

```bash
# From inside the private-chapters folder
python3 -m http.server 8080
```

Then open http://localhost:8080

## Project Structure

```
private-chapters/
├── index.html          # Homepage
├── signup.html         # Create account
├── login.html          # Log in
├── free-story.html     # The one free story
├── library.html        # Story list
├── pricing.html        # Pricing plans
├── README.md
├── css/                # (empty for now – using Tailwind CDN)
├── js/                 # (empty for now)
└── stories/            # Future story content
```

## Next Steps (Backend)

To make this a real product we still need:

- Real authentication (Clerk, Supabase Auth, or NextAuth)
- Database for users + stories
- Name personalization engine
- Stripe integration for payments
- ElevenLabs API for audio generation
- Admin panel to add new stories

---

Built as a prototype for Private Chapters.
