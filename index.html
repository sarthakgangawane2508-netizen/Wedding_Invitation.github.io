import { createFileRoute } from "@tanstack/react-router";
import { useEffect, useRef, useState, type ReactNode } from "react";
import video from "@/assets/palace_doors.mp4.asset.json";

export const Route = createFileRoute("/")({
  head: () => ({
    meta: [
      { title: "Amit & Jidnyasa — Wedding Invitation, 10 December 2026" },
      { name: "description", content: "You are invited to celebrate the wedding of Amit & Jidnyasa on 10 December 2026 at Anjani Lawns, Pune." },
      { property: "og:title", content: "Amit & Jidnyasa — Wedding Invitation" },
      { property: "og:description", content: "Join us on 10 December 2026 at Anjani Lawns and Mangal Karyalaya, Pune." },
      { property: "og:type", content: "website" },
      { name: "twitter:card", content: "summary_large_image" },
    ],
  }),
  component: Index,
});

const WEDDING = new Date("2026-12-10T12:19:00+05:30").getTime();
const MAPS = "https://www.google.com/maps/search/?api=1&query=" + encodeURIComponent("Anjani Lawns and Mangal Karyalaya, Shivane, Kondhwe-Kopre, Pune, Maharashtra 411023");

const EVENTS = [
  { name: "Wedding", date: "Thursday, 10 December 2026", time: "Muhurat 12:19 PM", icon: "❋" },
];

/* soft synthesized instrumental: tanpura-like drone + gentle raga notes */
function startMusic() {
  const Ctx = window.AudioContext || (window as unknown as { webkitAudioContext: typeof AudioContext }).webkitAudioContext;
  const ctx = new Ctx();
  const master = ctx.createGain();
  master.gain.setValueAtTime(0, ctx.currentTime);
  master.gain.linearRampToValueAtTime(0.18, ctx.currentTime + 4);
  const verb = ctx.createDelay(); verb.delayTime.value = 0.35;
  const fb = ctx.createGain(); fb.gain.value = 0.35;
  verb.connect(fb).connect(verb); verb.connect(master);
  master.connect(ctx.destination);
  const sa = 146.83;
  [sa / 2, sa * 0.75, sa, sa].forEach((f, i) => {
    const play = () => {
      const t = ctx.currentTime;
      const o = ctx.createOscillator(); o.type = "triangle"; o.frequency.value = f;
      const g = ctx.createGain();
      g.gain.setValueAtTime(0, t); g.gain.linearRampToValueAtTime(0.12, t + 0.05); g.gain.exponentialRampToValueAtTime(0.001, t + 3.5);
      o.connect(g); g.connect(master); g.connect(verb); o.start(t); o.stop(t + 3.6);
    };
    setTimeout(() => { play(); setInterval(play, 3200); }, i * 800);
  });
  const scale = [1, 9 / 8, 5 / 4, 3 / 2, 5 / 3, 2];
  setInterval(() => {
    if (Math.random() < 0.4) return;
    const t = ctx.currentTime;
    const o = ctx.createOscillator(); o.type = "sine";
    o.frequency.value = sa * 2 * scale[Math.floor(Math.random() * scale.length)]!;
    const g = ctx.createGain();
    g.gain.setValueAtTime(0, t); g.gain.linearRampToValueAtTime(0.08, t + 0.3); g.gain.exponentialRampToValueAtTime(0.001, t + 2.5);
    o.connect(g); g.connect(master); g.connect(verb); o.start(t); o.stop(t + 2.6);
  }, 1100);
  return ctx;
}

function Reveal({ children, className = "" }: { children: ReactNode; className?: string }) {
  const ref = useRef<HTMLDivElement>(null);
  const [shown, setShown] = useState(false);
  useEffect(() => {
    const el = ref.current; if (!el) return;
    const io = new IntersectionObserver(([e]) => { if (e?.isIntersecting) { setShown(true); io.disconnect(); } }, { threshold: 0.15 });
    io.observe(el); return () => io.disconnect();
  }, []);
  return <div ref={ref} className={`reveal ${shown ? "reveal-in" : ""} ${className}`}>{children}</div>;
}

function Ornament() {
  return <div className="my-4 flex items-center justify-center gap-3 text-gold"><span className="h-px w-12 bg-gold/60" />❖<span className="h-px w-12 bg-gold/60" /></div>;
}

function Section({ title, kicker, children }: { title: string; kicker: string; children: ReactNode }) {
  return (
    <section className="px-5 py-16 text-center">
      <Reveal>
        <p className="font-body text-xs uppercase tracking-[0.35em] text-maroon">{kicker}</p>
        <h2 className="mt-2 font-display text-4xl text-gold-shimmer sm:text-5xl">{title}</h2>
        <Ornament />
      </Reveal>
      {children}
    </section>
  );
}

function ScratchCard() {
  const canvas = useRef<HTMLCanvasElement>(null);
  const [done, setDone] = useState(false);
  useEffect(() => {
    const c = canvas.current; if (!c) return;
    const r = c.getBoundingClientRect(); c.width = r.width; c.height = r.height;
    const x = c.getContext("2d")!;
    const g = x.createLinearGradient(0, 0, c.width, c.height);
    g.addColorStop(0, "#b8862f"); g.addColorStop(0.5, "#f3d98b"); g.addColorStop(1, "#a8761f");
    x.fillStyle = g; x.fillRect(0, 0, c.width, c.height);
    x.fillStyle = "#6b1424"; x.font = "600 18px 'Cormorant Garamond', serif"; x.textAlign = "center";
    x.fillText("✦ Scratch to reveal ✦", c.width / 2, c.height / 2 + 6);
    let down = false, n = 0;
    const scratch = (e: PointerEvent) => {
      if (!down) return;
      const b = c.getBoundingClientRect();
      x.globalCompositeOperation = "destination-out";
      x.beginPath(); x.arc(e.clientX - b.left, e.clientY - b.top, 22, 0, Math.PI * 2); x.fill();
      if (++n % 15 === 0) {
        const d = x.getImageData(0, 0, c.width, c.height).data; let clear = 0;
        for (let i = 3; i < d.length; i += 32) if (d[i] === 0) clear++;
        if (clear / (d.length / 32) > 0.5) setDone(true);
      }
    };
    const dn = (e: PointerEvent) => { down = true; c.setPointerCapture(e.pointerId); scratch(e); };
    const up = () => { down = false; };
    c.addEventListener("pointerdown", dn); c.addEventListener("pointermove", scratch); c.addEventListener("pointerup", up);
    return () => { c.removeEventListener("pointerdown", dn); c.removeEventListener("pointermove", scratch); c.removeEventListener("pointerup", up); };
  }, []);
  return (
    <div className="relative mx-auto h-44 w-full max-w-sm overflow-hidden rounded-2xl border-2 border-gold bg-card shadow-royal">
      <div className="flex h-full flex-col items-center justify-center">
        <p className="font-body text-sm uppercase tracking-[0.3em] text-maroon">Thursday</p>
        <p className="font-display text-5xl text-gold-shimmer">10 December</p>
        <p className="font-display text-2xl text-maroon">2026</p>
      </div>
      <canvas ref={canvas} className={`absolute inset-0 h-full w-full touch-none transition-opacity duration-700 ${done ? "pointer-events-none opacity-0" : ""}`} />
    </div>
  );
}

function Countdown() {
  const [now, setNow] = useState<number | null>(null);
  useEffect(() => { setNow(Date.now()); const t = setInterval(() => setNow(Date.now()), 1000); return () => clearInterval(t); }, []);
  const diff = Math.max(0, WEDDING - (now ?? WEDDING));
  const parts = [["Days", Math.floor(diff / 864e5)], ["Hours", Math.floor(diff / 36e5) % 24], ["Minutes", Math.floor(diff / 6e4) % 60], ["Seconds", Math.floor(diff / 1e3) % 60]] as const;
  return (
    <div className="mx-auto grid max-w-md grid-cols-4 gap-2 sm:gap-4">
      {parts.map(([l, v]) => (
        <div key={l} className="rounded-xl border border-gold/60 bg-maroon py-4 text-cream shadow-royal">
          <div className="font-display text-3xl tabular-nums sm:text-4xl">{now === null ? "--" : String(v).padStart(2, "0")}</div>
          <div className="font-body text-[10px] uppercase tracking-widest text-gold-light">{l}</div>
        </div>
      ))}
    </div>
  );
}

function Rsvp() {
  const [sent, setSent] = useState<string | null>(null);
  const [err, setErr] = useState("");
  const [attending, setAttending] = useState("yes");
  if (sent) return <Reveal><p className="font-display text-2xl text-maroon">{attending === "yes" ? `Thank you, ${sent}! We can't wait to celebrate with you.` : `Thank you, ${sent}. You'll be missed!`}</p></Reveal>;
  return (
    <Reveal>
      <form className="mx-auto max-w-sm space-y-4 rounded-2xl border border-gold/60 bg-card p-6 text-left shadow-royal" onSubmit={(e) => {
        e.preventDefault();
        const f = new FormData(e.currentTarget);
        const name = String(f.get("name") ?? "").trim();
        if (!name || name.length > 100) return setErr("Please enter your name.");
        setSent(name);
      }}>
        <label className="block font-body text-sm text-maroon">Your name
          <input name="name" maxLength={100} className="mt-1 w-full rounded-lg border border-gold/50 bg-background px-3 py-2 text-foreground outline-none focus:border-maroon" />
        </label>
        <label className="block font-body text-sm text-maroon">Number of guests
          <select name="guests" className="mt-1 w-full rounded-lg border border-gold/50 bg-background px-3 py-2 text-foreground">
            {[1, 2, 3, 4, 5, 6].map((n) => <option key={n}>{n}</option>)}
          </select>
        </label>
        <div className="font-body text-sm text-maroon">Will you attend?
          <div className="mt-2 grid grid-cols-2 gap-2">
            {[["yes", "Joyfully accept"], ["no", "Regretfully decline"]].map(([v, l]) => (
              <button type="button" key={v} onClick={() => setAttending(v!)} className={`rounded-lg border px-2 py-2 text-sm transition ${attending === v ? "border-maroon bg-maroon text-cream" : "border-gold/50 text-maroon"}`}>{l}</button>
            ))}
          </div>
        </div>
        {err && <p className="text-sm text-destructive">{err}</p>}
        <button className="w-full rounded-full bg-maroon py-3 font-display text-lg tracking-wide text-cream shadow-royal transition hover:opacity-90">Send RSVP</button>
      </form>
    </Reveal>
  );
}

export function Index() {
  const vid = useRef<HTMLVideoElement>(null);
  const audio = useRef<AudioContext | null>(null);
  const [stage, setStage] = useState<"gate" | "opening" | "site">("gate");
  const [muted, setMuted] = useState(false);

  const enter = () => {
    setStage("opening");
    audio.current = startMusic();
    const v = vid.current;
    if (v) { v.muted = true; v.play().catch(() => setStage("site")); v.onended = () => setStage("site"); setTimeout(() => setStage("site"), 9000); }
  };
  const toggle = () => { const a = audio.current; if (!a) return; if (muted) void a.resume(); else void a.suspend(); setMuted(!muted); };

  return (
    <main className="min-h-screen bg-background text-foreground">
      {(
        <div className={`fixed inset-0 z-40 bg-maroon transition-opacity duration-[1500ms] ${stage === "site" ? "pointer-events-none opacity-0" : "opacity-100"}`}>
          <video ref={vid} src={video.url} playsInline muted preload="auto" className="h-full w-full object-cover" />
          {stage === "gate" && (
            <div className="absolute inset-x-0 bottom-[8%] flex flex-col items-center gap-6">
              <p className="font-display text-2xl text-cream drop-shadow">Amit & Jidnyasa</p>
              <button onClick={enter} className="glow-btn rounded-full border border-gold-light bg-maroon/70 px-10 py-4 font-display text-xl tracking-[0.2em] text-gold-light backdrop-blur">Tap to Enter</button>
            </div>
          )}
        </div>
      )}

      {stage !== "gate" && (
        <button onClick={toggle} aria-label={muted ? "Unmute music" : "Mute music"} className="fixed right-4 top-4 z-50 grid h-11 w-11 place-items-center rounded-full border border-gold bg-maroon text-gold-light shadow-royal">
          {muted ? "🔇" : "🔊"}
        </button>
      )}

      <div className="floral-frame mx-auto max-w-3xl">
        <header className="flex min-h-screen flex-col items-center justify-center px-6 text-center">
          <Reveal>
            <p className="font-body text-xs uppercase tracking-[0.4em] text-maroon">॥ Shree Ganeshaya Namah ॥</p>
            <p className="mt-6 font-body italic text-muted-foreground">Together with their families</p>
            <h1 className="mt-6 font-display text-6xl leading-tight text-gold-shimmer sm:text-8xl">Amit</h1>
            <p className="font-display text-3xl italic text-maroon">&</p>
            <h1 className="font-display text-6xl leading-tight text-gold-shimmer sm:text-8xl">Jidnyasa</h1>
            <Ornament />
            <p className="font-body uppercase tracking-[0.3em] text-maroon">request the honour of your presence</p>
            <p className="mt-10 animate-bounce text-gold">⌄</p>
          </Reveal>
        </header>

        <Section kicker="Mark your calendar" title="Save the Date"><Reveal><ScratchCard /><p className="mt-3 font-body text-sm italic text-muted-foreground">Scratch the gold with your finger</p></Reveal></Section>
        <Section kicker="The auspicious muhurat" title="Counting Down"><Reveal><Countdown /></Reveal></Section>
        <Section kicker="The auspicious day" title="Wedding">
          <div className="mx-auto grid max-w-xl gap-5">
            {EVENTS.map((e) => (
              <Reveal key={e.name}>
                <div className={`relative rounded-2xl border p-6 shadow-royal ${e.name === "Wedding" ? "border-gold bg-maroon text-cream" : "border-gold/60 bg-card"}`}>
                  <div className="text-3xl text-gold">{e.icon}</div>
                  <h3 className={`font-display text-3xl ${e.name === "Wedding" ? "text-gold-light" : "text-maroon"}`}>{e.name}</h3>
                  <p className="mt-2 font-body">{e.date}</p>
                  <p className="font-body font-semibold">{e.time}</p>
                </div>
              </Reveal>
            ))}
          </div>
        </Section>
        <Section kicker="Where we celebrate" title="The Venue">
          <Reveal>
            <h3 className="font-display text-2xl text-maroon">Anjani Lawns and Mangal Karyalaya</h3>
            <p className="mt-2 font-body text-muted-foreground">Shivane, Kondhwe-Kopre, Pune,<br />Maharashtra 411023</p>
            <a href={MAPS} target="_blank" rel="noreferrer" className="mt-6 inline-block rounded-full bg-maroon px-8 py-3 font-display text-lg tracking-wide text-cream shadow-royal">Get Directions</a>
          </Reveal>
        </Section>
        <Section kicker="Kindly respond" title="RSVP"><Rsvp /></Section>
        <footer className="pb-16 text-center font-display text-xl text-maroon"><Ornament />With love, Amit & Jidnyasa</footer>
      </div>
    </main>
  );
}
