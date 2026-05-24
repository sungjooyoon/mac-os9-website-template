# Mac OS 9 Website Template

A personal-website template styled after the Mac OS 9 desktop — draggable, resizable windows; a striped title-bar dock; the Chicago/Geneva/Monaco bitmap fonts; and three default apps (About Me, Blog, Terminal).

Built with Next.js 15 (App Router) + React 18 + Tailwind CSS.

## Getting started

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Make it yours

All personal content lives in a handful of files — drop in your details and you're done.

| File | What to change |
| --- | --- |
| `src/app/layout.tsx` | Page `<title>` and meta description |
| `src/components/MacHeader.tsx` | Menu-bar label and Apple-menu links (LinkedIn, GitHub, etc.) |
| `src/components/apps/AboutMe.tsx` | Your bio |
| `src/components/apps/Blog.tsx` | Blog posts (edit the `blogPosts` array) |
| `src/components/apps/Terminal.tsx` | Terminal banner and demo credentials |
| `public/images/pear1.png` | Favicon / Apple-menu icon |
| `public/assets/wallpaperdefault.webp` | Desktop wallpaper |
| `public/assets/{finder,blog,terminal}.png` | Desktop & dock icons |

## Project structure

```
src/
├── app/                # Next.js App Router entry
│   ├── layout.tsx      # Root layout + metadata
│   ├── page.tsx        # Renders <MacDesktop />
│   ├── globals.css     # Mac OS 9 styles + @font-face declarations
│   └── not-found.tsx
├── components/
│   ├── MacDesktop.tsx  # Desktop icons + wallpaper + dock + open apps
│   ├── MacHeader.tsx   # Top menu bar with clock and Apple menu
│   ├── MacWindow.tsx   # Draggable / resizable window chrome
│   ├── MacDock.tsx     # Bottom-left dock
│   ├── MacFolder.tsx   # Desktop icon with right-click icon picker
│   ├── MacWallpaper.tsx
│   ├── OpenApps.tsx    # Routes openApps from context to app components
│   ├── SimpleDraggable.tsx
│   └── apps/           # The three default apps
│       ├── AboutMe.tsx
│       ├── Blog.tsx
│       └── Terminal.tsx
└── context/
    └── AppContext.tsx  # Window state (open / minimize / z-index)
```

## Adding a new app

1. Create `src/components/apps/MyApp.tsx` exporting `MyApp({ id, name, position, zIndex })`. Wrap your content in `<MacWindow>`.
2. Register it in `src/components/OpenApps.tsx`:
   ```tsx
   if (app.type === 'myapp') return <MyApp key={app.id} {...app} />
   ```
3. Add a desktop icon in `src/components/MacDesktop.tsx` and/or a dock entry in `src/components/MacDock.tsx`.

## Deployment

Out of the box this deploys to Vercel — import the repo at [vercel.com/new](https://vercel.com/new). Any host that runs Next.js 15 will work (Netlify, AWS Amplify, self-hosted Node).

## License

MIT.
