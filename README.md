# venkata.pvk
for publicimport { useEffect, useState, FormEvent } from "react";
import { z } from "zod";
import { Button } from "@/components/ui/button";
import { Card } from "@/components/ui/card";
import { Input } from "@/components/ui/input";
import { Textarea } from "@/components/ui/textarea";
import { toast } from "@/hooks/use-toast";
import {
  FileText, ShieldCheck, Receipt, Calculator, KeyRound, FileSpreadsheet,
  FileCheck2, Truck, IdCard, HeartPulse, Award, UserCog, Banknote,
  Phone, Mail, MapPin, Menu, X, Trash2, Plus, GraduationCap,
  Facebook, Twitter, Linkedin, Instagram,
} from "lucide-react";

const contactSchema = z.object({
  name: z.string().trim().min(1, "Please enter your name").max(100, "Name must be under 100 characters"),
  email: z.string().trim().email("Please enter a valid email").max(255, "Email is too long"),
  message: z.string().trim().min(5, "Message must be at least 5 characters").max(1000, "Message must be under 1000 characters"),
});

type Service = { id: string; title: string; description: string; icon: string };

const ICONS: Record<string, any> = {
  FileText, ShieldCheck, Receipt, Calculator, KeyRound, FileSpreadsheet,
  FileCheck2, Truck, IdCard, HeartPulse, Award, UserCog, Banknote,
};

const DEFAULT_SERVICES: Service[] = [
  { id: "1", title: "Income Tax Return", description: "Hassle-free ITR filing for individuals & businesses.", icon: "FileText" },
  { id: "2", title: "GST Registration", description: "Quick GSTIN registration with full compliance.", icon: "ShieldCheck" },
  { id: "3", title: "GST Return Filing", description: "Monthly, quarterly & annual GST return filing.", icon: "Receipt" },
  { id: "4", title: "Account Works", description: "Bookkeeping, ledgers & financial statements.", icon: "Calculator" },
  { id: "5", title: "DSC (Digital Signature)", description: "Class 3 Digital Signature Certificates.", icon: "KeyRound" },
  { id: "6", title: "Provisional & Projected Reports", description: "Reports for loans and business planning.", icon: "FileSpreadsheet" },
  { id: "7", title: "TDS Return Filing", description: "Accurate TDS computation and filing.", icon: "FileCheck2" },
  { id: "8", title: "E-Way Bill", description: "E-Way Bill generation & management.", icon: "Truck" },
  { id: "9", title: "PAN and TAN Application", description: "New PAN/TAN application and corrections.", icon: "IdCard" },
  { id: "10", title: "Health Insurance", description: "Family & individual health insurance plans.", icon: "HeartPulse" },
  { id: "11", title: "Udyam Certificate", description: "MSME / Udyam registration assistance.", icon: "Award" },
  { id: "12", title: "Part-Time Accountant Services", description: "Flexible accounting for small businesses.", icon: "UserCog" },
  { id: "13", title: "Business Loan Assistance", description: "End-to-end loan documentation support.", icon: "Banknote" },
];

const STORAGE_KEY = "pvk_services_v1";

const Index = () => {
  const [services, setServices] = useState<Service[]>([]);
  const [adminMode, setAdminMode] = useState(false);
  const [navOpen, setNavOpen] = useState(false);
  const [newSvc, setNewSvc] = useState({ title: "", description: "", icon: "FileText" });

  useEffect(() => {
    const stored = localStorage.getItem(STORAGE_KEY);
    if (stored) {
      try { setServices(JSON.parse(stored)); return; } catch {}
    }
    setServices(DEFAULT_SERVICES);
  }, []);

  useEffect(() => {
    if (services.length) localStorage.setItem(STORAGE_KEY, JSON.stringify(services));
  }, [services]);

  const addService = (e: FormEvent) => {
    e.preventDefault();
    if (!newSvc.title.trim()) return;
    setServices(prev => [...prev, { ...newSvc, id: Date.now().toString() }]);
    setNewSvc({ title: "", description: "", icon: "FileText" });
    toast({ title: "Service added" });
  };

  const deleteService = (id: string) => {
    setServices(prev => prev.filter(s => s.id !== id));
    toast({ title: "Service removed" });
  };

  const handleContact = (e: FormEvent<HTMLFormElement>) => {
    e.preventDefault();
    const form = e.target as HTMLFormElement;
    const data = new FormData(form);
    const raw = {
      name: String(data.get("name") || ""),
      email: String(data.get("email") || ""),
      message: String(data.get("message") || ""),
    };

    const parsed = contactSchema.safeParse(raw);
    if (!parsed.success) {
      const first = parsed.error.issues[0];
      toast({
        title: "Please check your details",
        description: first?.message ?? "Invalid input",
        variant: "destructive",
      });
      return;
    }

    const { name, email, message } = parsed.data;
    const to = "pattikonda.venkatakrishna526@gmail.com";
    const subject = `New enquiry from ${name}`;
    const body = `Name: ${name}\r\nEmail: ${email}\r\n\r\n${message}`;
    const mailto = `mailto:${to}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`;

    // Use a hidden anchor click — most reliable cross-browser way to trigger mailto
    const a = document.createElement("a");
    a.href = mailto;
    a.rel = "noopener";
    document.body.appendChild(a);
    a.click();
    document.body.removeChild(a);

    toast({
      title: "Opening your email app…",
      description: `Your message will be sent to ${to}`,
    });
    form.reset();
  };

  const navLinks = [
    { href: "#home", label: "Home" },
    { href: "#about", label: "About" },
    { href: "#services", label: "Services" },
    { href: "#contact", label: "Contact" },
  ];

  return (
    <div className="min-h-screen bg-background text-foreground">
      {/* NAVIGATION */}
      <header className="fixed top-0 left-0 right-0 z-50 backdrop-blur-lg bg-background/80 border-b border-border">
        <nav className="container flex items-center justify-between h-16">
          <a href="#home" className="font-bold text-lg bg-gradient-primary bg-clip-text text-transparent">
            PVK Consulting
          </a>
          <div className="hidden md:flex items-center gap-8">
            {navLinks.map(l => (
              <a key={l.href} href={l.href} className="text-sm text-muted-foreground hover:text-primary transition-colors">
                {l.label}
              </a>
            ))}
            <Button asChild size="sm" className="bg-gradient-primary text-primary-foreground hover:opacity-90">
              <a href="#contact">Contact Now</a>
            </Button>
          </div>
          <button className="md:hidden" onClick={() => setNavOpen(!navOpen)} aria-label="Menu">
            {navOpen ? <X /> : <Menu />}
          </button>
        </nav>
        {navOpen && (
          <div className="md:hidden border-t border-border bg-background animate-fade-in">
            <div className="container py-4 flex flex-col gap-4">
              {navLinks.map(l => (
                <a key={l.href} href={l.href} onClick={() => setNavOpen(false)} className="text-sm text-muted-foreground">
                  {l.label}
                </a>
              ))}
            </div>
          </div>
        )}
      </header>

      {/* HERO */}
      <section id="home" className="relative pt-32 pb-24 overflow-hidden bg-gradient-hero">
        <div className="absolute inset-0 opacity-30 pointer-events-none"
          style={{ backgroundImage: "radial-gradient(circle at 20% 30%, hsl(199 89% 55% / 0.3), transparent 50%), radial-gradient(circle at 80% 70%, hsl(195 100% 65% / 0.2), transparent 50%)" }} />
        <div className="container relative animate-fade-in">
          <div className="max-w-3xl">
            <span className="inline-block px-4 py-1.5 rounded-full bg-primary/10 border border-primary/30 text-primary text-xs font-medium mb-6">
              Professional Tax & Finance Consulting
            </span>
            <h1 className="text-4xl md:text-6xl lg:text-7xl font-bold leading-tight mb-6">
              GST & Tax Consulting <span className="bg-gradient-primary bg-clip-text text-transparent">Services</span>
            </h1>
            <p className="text-lg md:text-xl text-muted-foreground mb-2">
              Pattikonda VenkataKrishna
            </p>
            <p className="text-sm md:text-base text-muted-foreground/80 mb-8 flex items-center gap-2">
              <GraduationCap className="w-4 h-4" /> B.Com (CA), MBA Finance
            </p>
            <div className="flex flex-wrap gap-4">
              <Button asChild size="lg" className="bg-gradient-primary text-primary-foreground hover:opacity-90 shadow-[var(--shadow-glow)]">
                <a href="#contact">Contact Now</a>
              </Button>
              <Button asChild size="lg" variant="outline">
                <a href="#services">Our Services</a>
              </Button>
            </div>
          </div>
        </div>
      </section>

      {/* ABOUT */}
      <section id="about" className="py-24">
        <div className="container grid md:grid-cols-2 gap-12 items-center">
          <div>
            <h2 className="text-3xl md:text-4xl font-bold mb-6">About Us</h2>
            <p className="text-muted-foreground mb-4 leading-relaxed">
              With strong expertise in <strong className="text-foreground">taxation, GST, and finance</strong>, we provide reliable
              consulting services for individuals, professionals, and businesses across India.
            </p>
            <p className="text-muted-foreground leading-relaxed">
              Led by Pattikonda VenkataKrishna (B.Com CA, MBA Finance), our practice focuses on accurate compliance,
              timely filings, and personalized financial guidance — helping you stay ahead of every deadline with confidence.
            </p>
            <div className="grid grid-cols-3 gap-4 mt-8">
              {[
                { n: "10+", l: "Years Experience" },
                { n: "500+", l: "Happy Clients" },
                { n: "13+", l: "Services" },
              ].map(s => (
                <div key={s.l} className="text-center p-4 rounded-lg bg-card border border-border">
                  <div className="text-2xl font-bold bg-gradient-primary bg-clip-text text-transparent">{s.n}</div>
                  <div className="text-xs text-muted-foreground mt-1">{s.l}</div>
                </div>
              ))}
            </div>
          </div>
          <Card className="p-8 bg-gradient-card border-border shadow-[var(--shadow-card)]">
            <div className="space-y-4">
              {["Trusted Tax Compliance", "GST Expertise", "Personalized Advisory", "Quick Turnaround"].map(item => (
                <div key={item} className="flex items-center gap-3">
                  <div className="w-10 h-10 rounded-lg bg-primary/15 flex items-center justify-center text-primary">
                    <ShieldCheck className="w-5 h-5" />
                  </div>
                  <span className="font-medium">{item}</span>
                </div>
              ))}
            </div>
          </Card>
        </div>
      </section>

      {/* SERVICES */}
      <section id="services" className="py-24 bg-secondary/30">
        <div className="container">
          <div className="flex flex-wrap items-end justify-between gap-4 mb-12">
            <div>
              <h2 className="text-3xl md:text-4xl font-bold mb-3">Our Services</h2>
              <p className="text-muted-foreground">Comprehensive tax and finance solutions under one roof.</p>
            </div>
            <Button variant="outline" size="sm" onClick={() => setAdminMode(!adminMode)}>
              {adminMode ? "Exit Admin" : "Admin Mode"}
            </Button>
          </div>

          {adminMode && (
            <Card className="p-6 mb-8 bg-gradient-card border-primary/30 animate-scale-in">
              <h3 className="font-semibold mb-4 flex items-center gap-2"><Plus className="w-4 h-4" /> Add a new service</h3>
              <form onSubmit={addService} className="grid md:grid-cols-4 gap-3">
                <Input placeholder="Title" value={newSvc.title} onChange={e => setNewSvc({...newSvc, title: e.target.value})} required />
                <Input placeholder="Description" className="md:col-span-2" value={newSvc.description} onChange={e => setNewSvc({...newSvc, description: e.target.value})} />
                <Button type="submit" className="bg-gradient-primary text-primary-foreground">Add Service</Button>
              </form>
            </Card>
          )}

          <div className="grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
            {services.map((s, i) => {
              const Icon = ICONS[s.icon] || FileText;
              return (
                <Card key={s.id} className="group relative p-6 bg-gradient-card border-border hover:border-primary/50 transition-all hover:-translate-y-1 hover:shadow-[var(--shadow-glow)]"
                  style={{ animationDelay: `${i * 50}ms` }}>
                  <div className="w-12 h-12 rounded-lg bg-primary/15 flex items-center justify-center text-primary mb-4 group-hover:scale-110 transition-transform">
                    <Icon className="w-6 h-6" />
                  </div>
                  <h3 className="font-semibold text-lg mb-2">{s.title}</h3>
                  <p className="text-sm text-muted-foreground">{s.description}</p>
                  {adminMode && (
                    <button onClick={() => deleteService(s.id)}
                      className="absolute top-3 right-3 p-2 rounded-md bg-destructive/10 text-destructive hover:bg-destructive hover:text-destructive-foreground transition"
                      aria-label="Delete service">
                      <Trash2 className="w-4 h-4" />
                    </button>
                  )}
                </Card>
              );
            })}
          </div>
        </div>
      </section>

      {/* CONTACT */}
      <section id="contact" className="py-24">
        <div className="container grid lg:grid-cols-2 gap-12">
          <div>
            <h2 className="text-3xl md:text-4xl font-bold mb-3">Get in Touch</h2>
            <p className="text-muted-foreground mb-8">Have a question or need a consultation? Reach out to us.</p>
            <div className="space-y-5 mb-8">
              <a href="tel:+917680869260" className="flex items-start gap-4 group">
                <div className="w-11 h-11 rounded-lg bg-primary/15 flex items-center justify-center text-primary group-hover:bg-primary group-hover:text-primary-foreground transition">
                  <Phone className="w-5 h-5" />
                </div>
                <div>
                  <div className="text-xs text-muted-foreground">Phone</div>
                  <div className="font-medium">+91 7680869260</div>
                </div>
              </a>
              <a href="mailto:pattikonda.venkatakrishna526@gmail.com" className="flex items-start gap-4 group">
                <div className="w-11 h-11 rounded-lg bg-primary/15 flex items-center justify-center text-primary group-hover:bg-primary group-hover:text-primary-foreground transition">
                  <Mail className="w-5 h-5" />
                </div>
                <div>
                  <div className="text-xs text-muted-foreground">Email</div>
                  <div className="font-medium break-all">pattikonda.venkatakrishna526@gmail.com</div>
                </div>
              </a>
              <div className="flex items-start gap-4">
                <div className="w-11 h-11 rounded-lg bg-primary/15 flex items-center justify-center text-primary">
                  <MapPin className="w-5 h-5" />
                </div>
                <div>
                  <div className="text-xs text-muted-foreground">Address</div>
                  <div className="font-medium">APHB Colony 09 Line, Near Housing Board Colony,<br />Guntur - 522004, Andhra Pradesh</div>
                </div>
              </div>
            </div>
            <div className="rounded-xl overflow-hidden border border-border h-64">
              <iframe
                title="Map"
                src="https://www.google.com/maps?q=APHB+Colony+Guntur+522004&output=embed"
                width="100%" height="100%" style={{ border: 0 }} loading="lazy"
              />
            </div>
          </div>

          <Card className="p-8 bg-gradient-card border-border h-fit">
            <h3 className="text-xl font-semibold mb-6">Send us a message</h3>
            <form onSubmit={handleContact} className="space-y-4">
              <div>
                <label className="text-sm text-muted-foreground mb-1.5 block">Name</label>
                <Input name="name" required placeholder="Your full name" />
              </div>
              <div>
                <label className="text-sm text-muted-foreground mb-1.5 block">Email</label>
                <Input name="email" required type="email" placeholder="you@example.com" />
              </div>
              <div>
                <label className="text-sm text-muted-foreground mb-1.5 block">Message</label>
                <Textarea name="message" required rows={5} placeholder="How can we help you?" />
              </div>
              <Button type="submit" className="w-full bg-gradient-primary text-primary-foreground hover:opacity-90">
                Send Message
              </Button>
            </form>
          </Card>
        </div>
      </section>

      {/* FOOTER */}
      <footer className="border-t border-border bg-secondary/20 py-12">
        <div className="container grid md:grid-cols-3 gap-8">
          <div>
            <div className="font-bold text-lg bg-gradient-primary bg-clip-text text-transparent mb-3">
              PVK Consulting
            </div>
            <p className="text-sm text-muted-foreground">
              GST & Tax Consulting Services by Pattikonda VenkataKrishna, B.Com (CA), MBA Finance.
            </p>
          </div>
          <div>
            <h4 className="font-semibold mb-3">Contact</h4>
            <ul className="space-y-2 text-sm text-muted-foreground">
              <li>+91 7680869260</li>
              <li className="break-all">pattikonda.venkatakrishna526@gmail.com</li>
              <li>Guntur - 522004, A.P.</li>
            </ul>
          </div>
          <div>
            <h4 className="font-semibold mb-3">Follow</h4>
            <div className="flex gap-3">
              {[Facebook, Twitter, Linkedin, Instagram].map((I, i) => (
                <a key={i} href="#" className="w-9 h-9 rounded-lg bg-card border border-border flex items-center justify-center text-muted-foreground hover:text-primary hover:border-primary transition">
                  <I className="w-4 h-4" />
                </a>
              ))}
            </div>
          </div>
        </div>
        <div className="container mt-8 pt-6 border-t border-border text-center text-xs text-muted-foreground">
          © {new Date().getFullYear()} Pattikonda VenkataKrishna. All rights reserved.
        </div>
      </footer>
    </div>
  );
};

export default Index;

