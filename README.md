import React, { useState } from "react";
import "./App.css";

// Sample logo/banner assets -- अपने images इस्तेमाल करें
const demoLogo = "logo.png";
const demoBanner = "banner.png";

// Admin password (example purpose only)
const ADMIN_PASSWORD = "cashport123";

function App() {
  // Banner file state
  const [bannerFile, setBannerFile] = useState(demoBanner);
  // Admin login state
  const [isAdmin, setIsAdmin] = useState(false);
  const [adminInput, setAdminInput] = useState("");
  
  // Admin file upload
  const handleBannerUpload = (event) => {
    const file = event.target.files[0];
    if (file) {
      const reader = new FileReader();
      reader.onload = (e) => setBannerFile(e.target.result);
      reader.readAsDataURL(file);
    }
  };
  // Admin login
  const handleAdminLogin = () => {
    if (adminInput === ADMIN_PASSWORD) setIsAdmin(true);
    else alert("Wrong password!");
  };

  return (
    <div className="min-h-screen bg-gradient-to-br from-blue-900 via-purple-900 to-black text-white font-sans">
      {/* HEADER */}
      <header className="flex flex-col items-center p-6 bg-black/80 shadow-lg">
        <img src={demoLogo} alt="CashPort Logo" className="h-20 w-20 rounded-full border-4 border-yellow-400 shadow mb-2" />
        <h1 className="text-4xl font-bold mb-2 text-gradient">CashPort</h1>
        <span className="text-xl mb-1">💎 Professional & Trustworthy</span>
        <span className="text-lg">Fast • Secure • Reliable 💰</span>
        <span className="text-lg">Your trusted currency exchange partner 🌍</span>
        <span className="text-lg">⚡ Instant transfers | 🔐 100% Safe</span>
        <span className="text-2xl mt-3 font-bold text-pink-400">💱 Where your money moves smarter.</span>
      </header>
      {/* MAIN GRID */}
      <main className="max-w-5xl mx-auto grid md:grid-cols-2 gap-10 p-4 mt-10">
        {/* Conversion calculator */}
        <section className="bg-gradient-to-tr from-purple-800 via-black to-blue-700 rounded-xl shadow p-7 flex flex-col justify-center items-center">
          <h2 className="text-2xl font-bold mb-6 text-green-400">Convert INR to USDT</h2>
          <div className="flex items-center space-x-5 mb-5">
            <span className="text-3xl font-bold text-yellow-300 bg-black/70 px-4 py-2 rounded-xl border-2 border-yellow-400">₹89</span>
            <span className="text-2xl text-white">→</span>
            <span className="text-3xl font-bold text-green-300 bg-black/70 px-4 py-2 rounded-xl border-2 border-green-400">1 USDT</span>
          </div>
          <input type="number" placeholder="Enter INR amount" className="w-full p-3 rounded-lg border-2 border-blue-400 focus:ring-4 focus:ring-blue-600 outline-none text-lg bg-black/60 text-white mb-3" />
          <input type="text" placeholder="Enter USDT wallet address" className="w-full p-3 rounded-lg border-2 border-pink-400 focus:ring-4 focus:ring-pink-600 outline-none text-lg bg-black/60 text-white mb-4" />
          <button className="bg-gradient-to-br from-pink-500 via-yellow-400 to-green-500 text-black font-bold text-lg px-8 py-3 rounded-xl shadow border-none">Instant Exchange</button>
        </section>
        {/* Banner/Offer Section from admin upload */}
        <section className="bg-gradient-to-tr from-blue-800 via-black to-pink-700 rounded-xl shadow p-7 flex flex-col items-center justify-center">
          <h3 className="text-xl font-bold mb-2 text-yellow-300">Latest Offer/Banner</h3>
          <img src={bannerFile} alt="Offer Banner" className="rounded-xl shadow-lg w-full max-w-sm mb-4" />
          <div className="mb-4">
            <b className="text-green-300">Fast, Secure, and Reliable Currency Exchange!</b>
          </div>
          <div className="flex gap-3 mt-4">
            <a href="https://api.whatsapp.com/send?phone=918302654565&text=CashPort" target="_blank" rel="noopener noreferrer" className="bg-green-500 text-white px-4 py-2 rounded hover:bg-green-700 font-bold">WhatsApp</a>
            <a href="https://www.instagram.com/cashport4/" target="_blank" rel="noopener noreferrer" className="bg-pink-500 text-white px-4 py-2 rounded hover:bg-pink-700 font-bold">Instagram</a>
            <a href="https://t.me/CashPort4" target="_blank" rel="noopener noreferrer" className="bg-blue-500 text-white px-4 py-2 rounded hover:bg-blue-700 font-bold">Telegram</a>
          </div>
        </section>
      </main>
      {/* ADMIN PANEL (protected, simple style for now) */}
      <div className="max-w-5xl mx-auto my-8 p-5 rounded-xl bg-black/40">
        <h2 className="text-2xl font-bold mb-4 text-yellow-300">Admin Panel (File Upload)</h2>
        {!isAdmin ? (
          <div>
            <input type="password" value={adminInput} onChange={e => setAdminInput(e.target.value)} placeholder="Enter admin password" className="p-2 rounded mr-2" />
            <button onClick={handleAdminLogin} className="bg-purple-500 px-4 py-2 rounded text-white">Login</button>
          </div>
        ) : (
          <div>
            <input type="file" accept="image/*" onChange={handleBannerUpload} className="p-2 mb-2" />
            <span className="text-green-300">File uploaded. Banner will update instantly!</span>
          </div>
        )}
      </div>
      {/* FOOTER */}
      <footer className="bg-black/80 text-center py-6 mt-12">
        <p className="text-yellow-300">Copyright © CashPort 2025 | Fast • Secure • Reliable</p>
      </footer>
    </div>
  );
}
export default App;
