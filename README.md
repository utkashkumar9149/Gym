import React from "react";
import { motion } from "framer-motion";

export default function GymLandingPage() {
  const plans = [
    { name: "Starter", price: "₹999/mo", perks: ["Access to gym floor", "1 group class/week", "Free fitness assessment"] },
    { name: "Pro", price: "₹1,799/mo", perks: ["Unlimited classes", "2 PT sessions/month", "Nutrition guidance"] },
    { name: "Elite", price: "₹2,999/mo", perks: ["Unlimited PT", "Sauna & recovery", "Personalised program"] }
  ];

  const trainers = [
    { name: "Amit Sharma", title: "Strength & Conditioning", bio: "5+ years coaching athletes & beginners.", img: "https://images.unsplash.com/photo-1554284126-aa88f22d8d6b?w=800&q=60" },
    { name: "Priya Patel", title: "Functional Training", bio: "Specialises in mobility & injury prevention.", img: "https://images.unsplash.com/photo-1544716278-ca5e3f4abd8c?w=800&q=60" },
    { name: "Karan Verma", title: "HIIT & Cardio", bio: "HIIT coach who makes cardio fun.", img: "https://images.unsplash.com/photo-1541532713592-79a0317b6b77?w=800&q=60" }
  ];

  return (
    <div className="min-h-screen bg-gradient-to-b from-gray-50 to-white text-gray-800">
      {/* Header */}
      <header className="max-w-6xl mx-auto px-6 py-6 flex items-center justify-between">
        <div className="flex items-center gap-3">
          <div className="w-12 h-12 bg-gradient-to-tr from-green-500 to-teal-400 rounded-xl flex items-center justify-center text-white font-bold">GF</div>
          <div>
            <h1 className="text-lg font-extrabold">Gaurav Fitness</h1>
            <p className="text-xs text-gray-500">Strength • Sweat • Success</p>
          </div>
        </div>
        <nav className="hidden md:flex gap-6 items-center text-sm text-gray-700">
          <a href="#plans" className="hover:text-green-600">Plans</a>
          <a href="#trainers" className="hover:text-green-600">Trainers</a>
          <a href="#about" className="hover:text-green-600">About</a>
          <a href="#contact" className="px-4 py-2 bg-green-600 text-white rounded-lg shadow">Join Now</a>
        </nav>
        <button className="md:hidden p-2 bg-gray-100 rounded-lg">Menu</button>
      </header>

      {/* Hero */}
      <section className="max-w-6xl mx-auto px-6 grid md:grid-cols-2 gap-8 items-center py-12">
        <div>
          <motion.h2 initial={{ y: 20, opacity: 0 }} animate={{ y: 0, opacity: 1 }} transition={{ duration: 0.5 }} className="text-4xl md:text-5xl font-extrabold leading-tight">
            Transform Your Body. <span className="text-green-600">Level Up</span> Your Life.
          </motion.h2>
          <p className="mt-4 text-gray-600">Personalised training, modern equipment, and nutrition plans that actually work. Friendly community — zero judgment.</p>

          <div className="mt-6 flex gap-4">
            <a href="#plans" className="inline-flex items-center gap-2 px-5 py-3 bg-green-600 text-white rounded-lg shadow hover:scale-[1.02]">See Plans</a>
            <a href="#contact" className="inline-flex items-center gap-2 px-5 py-3 border border-gray-200 rounded-lg">Book Free Trial</a>
          </div>

          <div className="mt-6 grid grid-cols-3 gap-4 text-sm text-gray-600">
            <div className="bg-white rounded-xl p-3 shadow-sm">
              <div className="font-semibold">Modern Equipment</div>
              <div className="text-xs mt-1">Free weights, machines & cardio</div>
            </div>
            <div className="bg-white rounded-xl p-3 shadow-sm">
              <div className="font-semibold">Certified Trainers</div>
              <div className="text-xs mt-1">Personalised coaching</div>
            </div>
            <div className="bg-white rounded-xl p-3 shadow-sm">
              <div className="font-semibold">Flexible Timing</div>
              <div className="text-xs mt-1">Open 5:00 AM – 11:00 PM</div>
            </div>
          </div>
        </div>

        <div className="relative">
          <div className="rounded-2xl overflow-hidden shadow-xl">
            <img src="https://images.unsplash.com/photo-1554284126-aa88f22d8d6b?w=1200&q=60" alt="gym" className="w-full h-96 object-cover" />
          </div>
          <div className="absolute bottom-6 left-6 bg-white/90 backdrop-blur-sm p-4 rounded-xl shadow-md">
            <div className="text-sm font-semibold">Start Today</div>
            <div className="text-xs text-gray-600">Free trial + body assessment</div>
          </div>
        </div>
      </section>

      {/* Plans */}
      <section id="plans" className="max-w-6xl mx-auto px-6 py-12">
        <h3 className="text-2xl font-bold">Membership Plans</h3>
        <p className="text-gray-600 mt-2">Simple pricing, no hidden fees. Choose what fits you.</p>

        <div className="mt-6 grid sm:grid-cols-3 gap-6">
          {plans.map((p) => (
            <motion.div key={p.name} whileHover={{ scale: 1.02 }} className="bg-white rounded-2xl p-6 shadow">
              <div className="flex items-center justify-between">
                <div>
                  <div className="text-lg font-semibold">{p.name}</div>
                  <div className="text-sm text-gray-500">Monthly</div>
                </div>
                <div className="text-2xl font-extrabold text-green-600">{p.price}</div>
              </div>

              <ul className="mt-4 space-y-2 text-sm text-gray-600">
                {p.perks.map((perk) => (
                  <li key={perk} className="flex items-start gap-2">
                    <span className="text-green-600 mt-1">•</span> {perk}
                  </li>
                ))}
              </ul>

              <div className="mt-6">
                <a href="#contact" className="block text-center px-4 py-2 bg-green-600 text-white rounded-lg">Choose {p.name}</a>
              </div>
            </motion.div>
          ))}
        </div>
      </section>

      {/* Trainers */}
      <section id="trainers" className="max-w-6xl mx-auto px-6 py-12 bg-gray-50 rounded-lg">
        <h3 className="text-2xl font-bold">Meet Our Trainers</h3>
        <p className="text-gray-600 mt-2">Certified professionals to guide your journey.</p>

        <div className="mt-6 grid sm:grid-cols-3 gap-6">
          {trainers.map((t) => (
            <div key={t.name} className="bg-white rounded-2xl p-4 shadow">
              <img src={t.img} alt={t.name} className="w-full h-44 object-cover rounded-xl" />
              <div className="mt-4">
                <div className="font-semibold">{t.name}</div>
                <div className="text-xs text-gray-500">{t.title}</div>
                <div className="text-sm mt-2 text-gray-600">{t.bio}</div>
                <div className="mt-3 flex gap-2">
                  <button className="px-3 py-2 border rounded-lg text-sm">View Schedule</button>
                  <button className="px-3 py-2 bg-green-600 text-white rounded-lg text-sm">Book</button>
                </div>
              </div>
            </div>
          ))}
        </div>
      </section>

      {/* About / Facilities */}
      <section id="about" className="max-w-6xl mx-auto px-6 py-12">
        <div className="grid md:grid-cols-2 gap-8 items-center">
          <div>
            <h3 className="text-2xl font-bold">State-of-the-art Facilities</h3>
            <p className="text-gray-600 mt-2">Cardio zone, free weights, functional training area, yoga studio, recovery zone with sauna & stretch equipment. Clean, ventilated, and COVID-conscious.</p>

            <ul className="mt-4 grid grid-cols-2 gap-2 text-sm text-gray-600">
              <li>• Free weights & racks</li>
              <li>• Cardio machines</li>
              <li>• Group classes</li>
              <li>• Personalized programming</li>
            </ul>
          </div>

          <div className="rounded-2xl overflow-hidden shadow">
            <img src="https://images.unsplash.com/photo-1554291522-2e6c0835b8f4?w=1200&q=60" alt="facilities" className="w-full h-64 object-cover" />
          </div>
        </div>
      </section>

      {/* Contact / CTA */}
      <section id="contact" className="max-w-6xl mx-auto px-6 py-12 bg-gradient-to-r from-white to-green-50 rounded-xl">
        <div className="grid md:grid-cols-2 gap-8 items-center">
          <div>
            <h3 className="text-2xl font-bold">Book a Free Trial</h3>
            <p className="text-gray-600 mt-2">Fill the form and we will call you to schedule a free assessment and gym tour.</p>

            <form className="mt-6 grid gap-3">
              <input className="p-3 border rounded-lg" placeholder="Full name" />
              <input className="p-3 border rounded-lg" placeholder="Phone number" />
              <input className="p-3 border rounded-lg" placeholder="Email (optional)" />
              <select className="p-3 border rounded-lg">
                <option>Interested in: Starter</option>
                <option>Pro</option>
                <option>Elite</option>
              </select>
              <button className="mt-2 px-4 py-3 bg-green-600 text-white rounded-lg">Request Call</button>
            </form>
          </div>

          <div className="space-y-4">
            <div className="bg-white p-4 rounded-xl shadow">
              <div className="text-sm text-gray-500">Location</div>
              <div className="font-semibold mt-1">Shjhanpur, Kanpur Dehat, Satti Road</div>
              <div className="text-xs mt-1 text-gray-600">Open 5:00 AM - 11:00 PM</div>
            </div>

            <div className="bg-white p-4 rounded-xl shadow">
              <div className="text-sm text-gray-500">Contact</div>
              <div className="font-semibold mt-1">+91 98765 43210</div>
              <div className="text-xs mt-1 text-gray-600">hello@gauravfitness.com</div>
            </div>

            <div className="bg-white p-4 rounded-xl shadow">
              <div className="text-sm text-gray-500">Follow us</div>
              <div className="mt-2 flex gap-2 text-sm">
                <a className="px-3 py-2 border rounded-lg">Instagram</a>
                <a className="px-3 py-2 border rounded-lg">Facebook</a>
              </div>
            </div>
          </div>
        </div>
      </section>

      {/* Footer */}
      <footer className="mt-12 border-t py-6">
        <div className="max-w-6xl mx-auto px-6 flex flex-col md:flex-row justify-between items-center text-sm text-gray-600">
          <div>© {new Date().getFullYear()} Gaurav Fitness. All rights reserved.</div>
          <div className="mt-3 md:mt-0">Designed with ❤️ — Ready to customise.</div>
        </div>
      </footer>
    </div>
  );
}
