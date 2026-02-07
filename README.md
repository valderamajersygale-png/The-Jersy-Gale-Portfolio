# The-Jersy-Gale-Portfolio
WELCOME!! I’m Jersy Gale Valderama | Future Computer Engineer &amp; Coffee Enthusiast. Currently navigating my first year of BS COE while fueling the community as a barista. I believe in hard work, continuous learning, and a good cup of coffee."

npm install framer-motion lucide-react

import React from 'react';
import { motion } from 'framer-motion';
import { Coffee, Code, MapPin, ExternalLink, Cpu, Terminal } from 'lucide-react';

const Portfolio = () => {
  // Placeholder images for programming/coffee as requested
  const coffeeImg = "https://images.unsplash.com/photo-1495474472287-4d71bcdd2085?auto=format&fit=crop&q=80&w=800";
  const programmingImg = "https://images.unsplash.com/photo-1517694712202-14dd9538aa97?auto=format&fit=crop&q=80&w=800";
  const espressoImg = "https://images.unsplash.com/photo-1510511459019-5dee997dd3ef?auto=format&fit=crop&q=80&w=800";

  return (
    <div className="min-h-screen bg-slate-50 text-slate-900 font-sans selection:bg-amber-200">
      
      {/* 1. HERO SECTION & IMAGE MASKING ANIMATION */}
      <section className="relative h-screen flex flex-col items-center justify-center overflow-hidden bg-white">
        <motion.div 
          initial={{ opacity: 0, y: 20 }}
          animate={{ opacity: 1, y: 0 }}
          className="text-center z-10"
        >
          <p className="text-amber-700 font-medium tracking-widest uppercase mb-4">Aspiring Computer Engineer</p>
          
          {/* IMAGE MASKING ANIMATION */}
          <div className="relative inline-block">
            <motion.h1 
              initial={{ scale: 0.9 }}
              animate={{ scale: 1 }}
              transition={{ duration: 1, ease: "easeOut" }}
              className="text-7xl md:text-9xl font-black uppercase tracking-tighter leading-none text-transparent bg-clip-text"
              style={{
                backgroundImage: `url(${programmingImg})`,
                backgroundSize: 'cover',
                backgroundPosition: 'center',
                WebkitBackgroundClip: 'text',
              }}
            >
              JERSY GALE
            </motion.h1>
            {/* Secondary animation layer */}
            <motion.div 
              animate={{ opacity: [0.5, 0.8, 0.5] }}
              transition={{ repeat: Infinity, duration: 3 }}
              className="absolute inset-0 text-7xl md:text-9xl font-black uppercase tracking-tighter leading-none text-transparent border-2 border-amber-500/20 pointer-events-none"
              style={{ WebkitTextStroke: '1px rgba(217, 119, 6, 0.3)' }}
            >
              JERSY GALE
            </motion.div>
          </div>
          
          <h2 className="text-4xl md:text-6xl font-light text-slate-400 mt-2">Valderama</h2>
        </motion.div>

        {/* Animated Background Graphics */}
        <div className="absolute inset-0 opacity-10 pointer-events-none">
          <motion.div 
            animate={{ rotate: 360 }}
            transition={{ duration: 50, repeat: Infinity, ease: "linear" }}
            className="absolute -top-24 -left-24 w-96 h-96 border-[40px] border-amber-500 rounded-full" 
          />
          <motion.div 
            animate={{ x: [0, 100, 0], y: [0, 50, 0] }}
            transition={{ duration: 20, repeat: Infinity }}
            className="absolute top-1/2 right-0 w-64 h-64 bg-slate-300 rounded-full blur-3xl" 
          />
        </div>
      </section>

      {/* 2. ABOUT ME SECTION */}
      <section className="py-24 px-6 max-w-6xl mx-auto grid md:grid-cols-2 gap-16 items-center">
        <motion.div 
          whileInView={{ opacity: 1, x: 0 }}
          initial={{ opacity: 0, x: -50 }}
          viewport={{ once: true }}
          className="space-y-6"
        >
          <div className="inline-flex items-center space-x-2 bg-amber-100 text-amber-800 px-4 py-1 rounded-full text-sm font-bold">
            <Coffee size={16} />
            <span>Student & Barista</span>
          </div>
          <h3 className="text-4xl font-bold tracking-tight">Caffeine by shift, <br/><span className="text-amber-600">Engineering by degree.</span></h3>
          <p className="text-lg text-slate-600 leading-relaxed">
            I'm a 1st-year BS in Computer Engineering student. Balancing the precision of logic gates with the art of pulling the perfect espresso shot. I thrive at the intersection of human connection and technical problem-solving.
          </p>
          <div className="grid grid-cols-2 gap-4 pt-4">
            <div className="p-4 bg-white border border-slate-200 rounded-2xl shadow-sm">
              <Cpu className="text-amber-600 mb-2" />
              <h4 className="font-bold">Hardware</h4>
              <p className="text-sm text-slate-500">Exploring the core of computing systems.</p>
            </div>
            <div className="p-4 bg-white border border-slate-200 rounded-2xl shadow-sm">
              <Terminal className="text-amber-600 mb-2" />
              <h4 className="font-bold">Software</h4>
              <p className="text-sm text-slate-500">Building logic with HTML, CSS, and React.</p>
            </div>
          </div>
        </motion.div>

        <motion.div 
          whileInView={{ opacity: 1, scale: 1 }}
          initial={{ opacity: 0, scale: 0.8 }}
          viewport={{ once: true }}
          className="relative"
        >
          <div className="aspect-[4/5] rounded-3xl overflow-hidden shadow-2xl">
            {/* Place your uploaded image here */}
            <img src={espressoImg} alt="Barista Work" className="w-full h-full object-cover hover:scale-110 transition duration-700" />
          </div>
          <div className="absolute -bottom-6 -right-6 w-48 h-48 rounded-2xl border-8 border-slate-50 overflow-hidden shadow-xl">
             <img src={coffeeImg} alt="Programming" className="w-full h-full object-cover" />
          </div>
        </motion.div>
      </section>

      {/* 3. LOCATION FEATURE (MAP INTERFACE) */}
      <section className="py-24 bg-slate-900 text-white">
        <div className="max-w-6xl mx-auto px-6">
          <div className="flex flex-col md:flex-row justify-between items-end mb-12 gap-6">
            <div>
              <h3 className="text-4xl font-bold flex items-center gap-3">
                <MapPin className="text-amber-500" /> Current Location
              </h3>
              <p className="text-slate-400 mt-2">Visit me or let's grab a coffee near my area.</p>
            </div>
            <a 
              href="https://www.google.com/maps/dir/''/ICCT+-+Antipolo+Campus,+J.+Sumulong+Street,+Antipolo,+1870+Rizal/@14.5887331,121.166508,15z/data=!3m1!4b1!4m14!4m13!1m5!1m1!1s0x3397bf452f5794df:0x4923d36690535145!2m2!1d121.1849579!2d14.5916666!1m5!1m1!1s0x3397b8aaa2a67be9:0xfc1aa4217b71bb46!2m2!1d121.169658!2d14.5834369!3e0?entry=ttu&g_ep=EgoyMDI2MDIwNC4wIKXMDSoASAFQAw%3D%3D" 
              target="_blank" 
              rel="noopener noreferrer"
              className="flex items-center gap-2 bg-amber-600 hover:bg-amber-500 text-white px-6 py-3 rounded-xl font-bold transition-all shadow-lg shadow-amber-900/20"
            >
              Open in Google Maps <ExternalLink size={18} />
            </a>
          </div>

          <div className="rounded-3xl overflow-hidden h-[500px] border border-slate-800 shadow-2xl relative group">
            {/* The actual Map iframe */}
            <iframe 
              src="https://www.google.com/maps/embed?pb=!1m14!1m12!1m3!1d15444.604104085458!2d121.12445!3d14.588833!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!5e0!3m2!1sen!2sph!4v1700000000000!5m2!1sen!2sph"
              width="100%" 
              height="100%" 
              style={{ border: 0, filter: 'invert(90%) hue-rotate(180deg) brightness(95%) contrast(90%)' }} 
              allowFullScreen="" 
              loading="lazy" 
              referrerPolicy="no-referrer-when-downgrade"
              title="Location Map"
            />
            
            {/* Interface Overlay to make it look like a custom UI */}
            <div className="absolute top-4 left-4 bg-slate-800/90 backdrop-blur-md p-4 rounded-2xl border border-slate-700 pointer-events-none">
              <div className="flex items-center gap-3">
                <div className="w-3 h-3 bg-red-500 rounded-full animate-pulse" />
                <span className="text-sm font-mono tracking-tighter">SIGNAL STABLE: 14.5888° N, 121.1245° E</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      {/* FOOTER */}
      <footer className="py-12 text-center border-t border-slate-200">
        <p className="text-slate-500">© 2024 Jersy Gale Valderama. Built with React & Tailwind.</p>
      </footer>
    </div>
  );
};

export default Portfolio;
