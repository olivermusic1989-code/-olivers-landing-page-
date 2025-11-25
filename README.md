import React from 'react';
import { motion } from 'framer-motion';
import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Mail, Phone, MapPin } from 'lucide-react';

// Single-file React component (Tailwind-ready). Default export at bottom.
// Replace placeholder text, images, and links with your real content.

const Hero = () => (
  <section className="bg-gradient-to-r from-slate-900 via-slate-800 to-slate-700 text-white py-20">
    <div className="container mx-auto px-6 lg:px-20 grid gap-12 lg:grid-cols-2 items-center">
      <motion.div initial={{ opacity: 0, x: -30 }} animate={{ opacity: 1, x: 0 }} transition={{ duration: 0.5 }}>
        <h1 className="text-4xl lg:text-5xl font-extrabold leading-tight">Oliver's — Fast, Clean Site Docs</h1>
        <p className="mt-4 text-lg max-w-xl">As-built drawings, utility layouts, and daily jobsite reports made for contractors who hate surprises. 24–48 hour turnaround. Local, reliable, and priced for builders.</p>
        <div className="mt-6 flex gap-3">
          <a href="#contact" className="inline-block"><Button className="bg-blue-600 hover:bg-blue-700 hover:shadow-[0_0_18px_rgba(37,99,235,0.65)] transition-all duration-300 text-white font-semibold">Get a Quote</Button></a>
          <a href="#services" className="inline-block"><Button className="bg-blue-600 hover:bg-blue-700 hover:shadow-[0_0_18px_rgba(37,99,235,0.65)] transition-all duration-300 text-white font-semibold" variant="ghost">See Services</Button></a>
        </div>
        <div className="mt-8 grid grid-cols-3 gap-4">
          <div className="text-sm">
            <div className="font-bold">$150</div>
            <div className="text-muted-foreground">Starter Job</div>
          </div>
          <div className="text-sm">
            <div className="font-bold">24–48h</div>
            <div className="text-muted-foreground">Typical Turnaround</div>
          </div>
          <div className="text-sm">
            <div className="font-bold">Satisfaction</div>
            <div className="text-muted-foreground">Guaranteed</div>
          </div>
        </div>
      </motion.div>

      <motion.div initial={{ opacity: 0, y: 20 }} animate={{ opacity: 1, y: 0 }} transition={{ duration: 0.6 }}>
        <Card className="p-6 shadow-2xl rounded-2xl border border-slate-200 bg-white text-slate-900">
          <CardContent>
            <h3 className="text-xl font-bold">Book a Fast Job</h3>
            <p className="text-sm mt-1">Tell us what you need and we’ll get back with a firm quote.</p>
            <form className="mt-4 grid gap-3">
              <input className="border rounded-md p-3" placeholder="Name" />
              <input className="border rounded-md p-3" placeholder="Phone or Email" />
              <input className="border rounded-md p-3" placeholder="Project (fence, shed, utility)" />
              <Button className="bg-blue-600 hover:bg-blue-700 hover:shadow-[0_0_18px_rgba(37,99,235,0.65)] transition-all duration-300 text-white font-semibold" type="submit">Request Quote</Button>
            </form>
            <div className="mt-4 text-sm text-muted-foreground">Or call <a href="tel:+15555555555" className="underline">(555) 555-5555</a></div>
          </CardContent>
        </Card>
      </motion.div>
    </div>
  </section>
);

const Services = () => (
  <section id="services" className="py-20">
    <div className="container mx-auto px-6 lg:px-20">
      <h2 className="text-3xl font-extrabold">Services</h2>
      <p className="mt-2 text-muted-foreground max-w-2xl">Built for contractors, property owners, and realtors — clear, dependable documentation that saves time and money.</p>

      <div className="mt-8 grid gap-6 grid-cols-1 md:grid-cols-3">
        <Card className="p-6 rounded-2xl">
          <CardContent>
            <h3 className="text-xl font-bold">As-Built Drawings</h3>
            <p className="mt-2 text-sm">Clean drawings that show existing conditions with measurements and callouts.
            Ideal for permits and contractor handoffs.</p>
            <div className="mt-4 font-semibold">From $250</div>
          </CardContent>
        </Card>

        <Card className="p-6 rounded-2xl">
          <CardContent>
            <h3 className="text-xl font-bold">Utility Layouts</h3>
            <p className="mt-2 text-sm">Locate and document utilities — old and new. Includes depth and reference nails when applicable.</p>
            <div className="mt-4 font-semibold">From $350</div>
          </CardContent>
        </Card>

        <Card className="p-6 rounded-2xl">
          <CardContent>
            <h3 className="text-xl font-bold">Daily Jobsite Reports</h3>
            <p className="mt-2 text-sm">Custom daily logs with photos and notes — exportable as PDF for your records.</p>
            <div className="mt-4 font-semibold">From $150 / day</div>
          </CardContent>
        </Card>
      </div>
    </div>
  </section>
);

const Products = () => (
  <section className="py-20 bg-white">
    <div className="container mx-auto px-6 lg:px-20">
      <h2 className="text-3xl font-extrabold">Digital Products</h2>
      <p className="mt-2 text-muted-foreground">One-time templates and starter packs you can buy and use today.</p>

      <div className="mt-8 grid gap-6 grid-cols-1 md:grid-cols-3">
        <div className="border rounded-2xl p-6">
          <h3 className="font-bold">Jobsite Daily Log</h3>
          <p className="mt-2 text-sm">PDF + editable template. Use it to standardize reporting.</p>
          <div className="mt-4 font-semibold">$19</div>
          <div className="mt-4"><Button className="bg-blue-600 hover:bg-blue-700 hover:shadow-[0_0_18px_rgba(37,99,235,0.65)] transition-all duration-300 text-white font-semibold" variant="outline">Buy</Button></div>
        </div>

        <div className="border rounded-2xl p-6">
          <h3 className="font-bold">As-Built Template</h3>
          <p className="mt-2 text-sm">CAD-friendly starter file and checklist.</p>
          <div className="mt-4 font-semibold">$29</div>
          <div className="mt-4"><Button className="bg-blue-600 hover:bg-blue-700 hover:shadow-[0_0_18px_rgba(37,99,235,0.65)] transition-all duration-300 text-white font-semibold" variant="outline">Buy</Button></div>
        </div>

        <div className="border rounded-2xl p-6">
          <h3 className="font-bold">Utility Replacement Report</h3>
          <p className="mt-2 text-sm">Form designed for crews to capture depth/material/notes/photos.</p>
          <div className="mt-4 font-semibold">$39</div>
          <div className="mt-4"><Button className="bg-blue-600 hover:bg-blue-700 hover:shadow-[0_0_18px_rgba(37,99,235,0.65)] transition-all duration-300 text-white font-semibold" variant="outline">Buy</Button></div>
        </div>
      </div>
    </div>
  </section>
);

const Contact = () => (
  <section id="contact" className="py-20">
    <div className="container mx-auto px-6 lg:px-20 grid grid-cols-1 lg:grid-cols-2 gap-10 items-center">
      <div>
        <h2 className="text-3xl font-extrabold">Get a Quote</h2>
        <p className="mt-2 text-muted-foreground">Send the project details and we’ll reply with a firm estimate.</p>

        <div className="mt-6 grid gap-4">
          <div className="flex items-start gap-3">
            <MapPin size={18} />
            <div>
              <div className="font-semibold">Based in:</div>
              <div className="text-sm text-muted-foreground">Your City, State</div>
            </div>
          </div>

          <div className="flex items-start gap-3">
            <Phone size={18} />
            <div>
              <div className="font-semibold">Phone</div>
              <a href="tel:+15555555555" className="text-sm text-muted-foreground">(555) 555-5555</a>
            </div>
          </div>

          <div className="flex items-start gap-3">
            <Mail size={18} />
            <div>
              <div className="font-semibold">Email</div>
              <a href="mailto:hello@oliverservices.com" className="text-sm text-muted-foreground">hello@oliverservices.com</a>
            </div>
          </div>
        </div>
      </div>

      <div>
        <Card className="rounded-2xl p-6">
          <CardContent>
            <form className="grid gap-3">
              <input className="border rounded-md p-3" placeholder="Name" />
              <input className="border rounded-md p-3" placeholder="Email or Phone" />
              <textarea className="border rounded-md p-3 h-32" placeholder="Project details: location, job type, deadline"></textarea>
              <div className="flex justify-between items-center">
                <div className="text-sm text-muted-foreground">We'll reply within 24–48 hours</div>
                <Button className="bg-blue-600 hover:bg-blue-700 hover:shadow-[0_0_18px_rgba(37,99,235,0.65)] transition-all duration-300 text-white font-semibold" type="submit">Send Request</Button>
              </div>
            </form>
          </CardContent>
        </Card>
      </div>
    </div>
  </section>
);

const Footer = () => (
  <footer className="border-t mt-10 py-8 bg-white">
    <div className="container mx-auto px-6 lg:px-20 flex flex-col md:flex-row justify-between items-center gap-4">
      <div className="text-sm">© {new Date().getFullYear()} Oliver's — Built for builders.</div>
      <div className="flex gap-4">
        <a href="#services" className="text-sm">Services</a>
        <a href="#contact" className="text-sm">Contact</a>
        <a href="#" className="text-sm">Privacy</a>
      </div>
    </div>
  </footer>
);

export default function LandingPage() {
  return (
    <div className="font-sans text-slate-900 bg-slate-50">
      <header className="py-4 bg-white border-b">
        <div className="container mx-auto px-6 lg:px-20 flex justify-between items-center">
          <div className="text-xl font-bold">Oliver's</div>
          <nav className="hidden md:flex gap-6 items-center">
            <a href="#services" className="hover:underline">Services</a>
            <a href="#contact" className="hover:underline">Contact</a>
            <a href="#products" className="hover:underline">Products</a>
            <Button className="bg-blue-600 hover:bg-blue-700 hover:shadow-[0_0_18px_rgba(37,99,235,0.65)] transition-all duration-300 text-white font-semibold">Get Quote</Button>
          </nav>
          <div className="md:hidden">{/* mobile menu placeholder */}</div>
        </div>
      </header>

      <main>
        <Hero />
        <Services />
        <Products />
        <Contact />
      </main>

      <Footer />
    </div>
  );
}
