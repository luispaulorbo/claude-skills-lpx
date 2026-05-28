# Framer Motion Animation Patterns

Production-ready animation patterns for LPX Dev projects. Copy, adapt, and use.

---

## Setup

```tsx
// Always wrap the app in AnimatePresence for page transitions
import { AnimatePresence, motion } from 'framer-motion'

// Easing curves — these feel physical, not mechanical
const EASE_OUT_EXPO = [0.22, 1, 0.36, 1]
const EASE_IN_OUT = [0.76, 0, 0.24, 1]
const SPRING_SNAPPY = { type: "spring", stiffness: 400, damping: 17 }
const SPRING_GENTLE = { type: "spring", stiffness: 200, damping: 20 }
```

---

## Section Entry (Scroll-Triggered)

The baseline animation every section gets. Fades up as it enters the viewport.

```tsx
const sectionVariants = {
  hidden: { opacity: 0, y: 40 },
  visible: {
    opacity: 1,
    y: 0,
    transition: { duration: 0.6, ease: [0.22, 1, 0.36, 1] }
  }
}

// Usage
<motion.section
  variants={sectionVariants}
  initial="hidden"
  whileInView="visible"
  viewport={{ once: true, margin: "-80px" }}
>
  {/* content */}
</motion.section>
```

---

## Stagger Grid

For feature cards, service cards, team members, testimonials — any grid of repeated items.

```tsx
const containerVariants = {
  hidden: {},
  visible: {
    transition: {
      staggerChildren: 0.08,
      delayChildren: 0.1
    }
  }
}

const itemVariants = {
  hidden: { opacity: 0, y: 24 },
  visible: {
    opacity: 1,
    y: 0,
    transition: { duration: 0.5, ease: [0.22, 1, 0.36, 1] }
  }
}

// Usage
<motion.div
  className="grid grid-cols-3 gap-6"
  variants={containerVariants}
  initial="hidden"
  whileInView="visible"
  viewport={{ once: true, margin: "-60px" }}
>
  {items.map((item) => (
    <motion.div key={item.id} variants={itemVariants}>
      <Card {...item} />
    </motion.div>
  ))}
</motion.div>
```

---

## Hero Headline (Word by Word)

Splits headline into words, each entering staggered.

```tsx
function AnimatedHeadline({ text }: { text: string }) {
  const words = text.split(' ')

  return (
    <h1 className="flex flex-wrap gap-x-3">
      {words.map((word, i) => (
        <motion.span
          key={i}
          initial={{ opacity: 0, y: 20 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{
            duration: 0.5,
            delay: i * 0.06,
            ease: [0.22, 1, 0.36, 1]
          }}
        >
          {word}
        </motion.span>
      ))}
    </h1>
  )
}
```

---

## Button Micro-Interactions

Every button on the site. Non-negotiable.

```tsx
<motion.button
  whileHover={{ scale: 1.02 }}
  whileTap={{ scale: 0.97 }}
  transition={{ type: "spring", stiffness: 400, damping: 17 }}
  className="..."
>
  Click me
</motion.button>
```

**For icon buttons (close, arrow, social):**
```tsx
<motion.button
  whileHover={{ scale: 1.1, rotate: 5 }}
  whileTap={{ scale: 0.9 }}
  transition={{ type: "spring", stiffness: 500, damping: 15 }}
>
  <Icon />
</motion.button>
```

---

## Card Hover Lift

For any card that should feel tactile.

```tsx
<motion.div
  whileHover={{
    y: -6,
    boxShadow: "0 20px 40px rgba(0,0,0,0.12)"
  }}
  transition={{ type: "spring", stiffness: 300, damping: 20 }}
  className="rounded-2xl border border-neutral-100 p-6 bg-white"
>
  {/* card content */}
</motion.div>
```

---

## Image Reveal

For portfolio grids, before/after reveals, or any image that should have a dramatic entrance.

```tsx
<motion.div
  initial={{ clipPath: "inset(0 100% 0 0)" }}
  whileInView={{ clipPath: "inset(0 0% 0 0)" }}
  viewport={{ once: true }}
  transition={{ duration: 0.8, ease: [0.76, 0, 0.24, 1] }}
>
  <img src="..." alt="..." />
</motion.div>
```

**Fade-in with scale (for hero images):**
```tsx
<motion.img
  initial={{ opacity: 0, scale: 1.05 }}
  animate={{ opacity: 1, scale: 1 }}
  transition={{ duration: 1, ease: [0.22, 1, 0.36, 1] }}
  src="..."
  alt="..."
/>
```

---

## Nav Link Underline

Animated underline that slides in on hover.

```tsx
function NavLink({ href, children }: { href: string; children: React.ReactNode }) {
  return (
    <a href={href} className="relative group text-sm font-medium">
      {children}
      <motion.span
        className="absolute -bottom-0.5 left-0 h-px w-full bg-current"
        initial={{ scaleX: 0, originX: 0 }}
        whileHover={{ scaleX: 1 }}
        transition={{ duration: 0.25, ease: [0.22, 1, 0.36, 1] }}
      />
    </a>
  )
}
```

---

## Counter / Number Animation

For stats sections ("500+ clients", "98% satisfaction").

```tsx
import { useMotionValue, useSpring, useInView, useEffect } from 'framer-motion'

function AnimatedNumber({ target }: { target: number }) {
  const ref = useRef(null)
  const isInView = useInView(ref, { once: true })
  const motionValue = useMotionValue(0)
  const spring = useSpring(motionValue, { stiffness: 80, damping: 20 })
  const [display, setDisplay] = useState(0)

  useEffect(() => {
    if (isInView) motionValue.set(target)
  }, [isInView])

  useEffect(() => {
    spring.on("change", (v) => setDisplay(Math.round(v)))
  }, [spring])

  return <span ref={ref}>{display}</span>
}
```

---

## Page Transition (App Router / React Router)

Smooth fade between pages.

```tsx
// Wrap each page component
<motion.div
  initial={{ opacity: 0, y: 10 }}
  animate={{ opacity: 1, y: 0 }}
  exit={{ opacity: 0, y: -10 }}
  transition={{ duration: 0.3, ease: [0.22, 1, 0.36, 1] }}
>
  {/* page content */}
</motion.div>
```

---

## Horizontal Scroll (Testimonials / Logo Strip)

Draggable horizontal scroll for testimonials or logo cloud.

```tsx
<motion.div
  className="flex gap-6 cursor-grab active:cursor-grabbing overflow-hidden"
  drag="x"
  dragConstraints={{ right: 0, left: -totalWidth }}
  dragElastic={0.1}
>
  {items.map((item) => (
    <motion.div key={item.id} className="flex-none w-80">
      <TestimonialCard {...item} />
    </motion.div>
  ))}
</motion.div>
```

---

## Floating / Parallax Decoration

For subtle background elements that add depth.

```tsx
import { useScroll, useTransform } from 'framer-motion'

function ParallaxElement({ children }: { children: React.ReactNode }) {
  const { scrollY } = useScroll()
  const y = useTransform(scrollY, [0, 500], [0, -80])

  return <motion.div style={{ y }}>{children}</motion.div>
}
```

---

## Accordion / FAQ

Animated expand/collapse for FAQ sections.

```tsx
function FAQItem({ question, answer }: { question: string; answer: string }) {
  const [open, setOpen] = useState(false)

  return (
    <div className="border-b border-neutral-200">
      <button
        className="w-full text-left py-5 flex justify-between items-center"
        onClick={() => setOpen(!open)}
      >
        <span className="font-medium">{question}</span>
        <motion.span
          animate={{ rotate: open ? 45 : 0 }}
          transition={{ duration: 0.2 }}
        >
          <Plus className="w-5 h-5" />
        </motion.span>
      </button>
      <AnimatePresence>
        {open && (
          <motion.div
            initial={{ height: 0, opacity: 0 }}
            animate={{ height: "auto", opacity: 1 }}
            exit={{ height: 0, opacity: 0 }}
            transition={{ duration: 0.3, ease: [0.22, 1, 0.36, 1] }}
            className="overflow-hidden"
          >
            <p className="pb-5 text-neutral-600">{answer}</p>
          </motion.div>
        )}
      </AnimatePresence>
    </div>
  )
}
```

---

## Performance Notes

- Always use `transform` and `opacity` — these are GPU-composited, no layout recalculation
- Avoid animating `width`, `height`, `top`, `left`, `margin`, `padding` — these trigger layout
- Use `will-change: transform` sparingly and only when actually animating
- `viewport={{ once: true }}` prevents re-triggering on scroll back up (better UX)
- On mobile, reduce motion if user has `prefers-reduced-motion`:

```tsx
import { useReducedMotion } from 'framer-motion'

function AnimatedSection({ children }) {
  const reduce = useReducedMotion()
  return (
    <motion.div
      initial={{ opacity: 0, y: reduce ? 0 : 40 }}
      whileInView={{ opacity: 1, y: 0 }}
      viewport={{ once: true }}
    >
      {children}
    </motion.div>
  )
}
```
