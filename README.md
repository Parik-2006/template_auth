
# ⚡ Find Your Squad

> **A Modern Team-Finding Platform for Hackathons & Tech Events**
> *Built for Students, Developers, and Event Organizers.*

---

## 📖 Project Objective

Modern hackathons and tech events often struggle with:
* **Team Discovery:** Participants find it hard to connect with others who have complementary skills.
* **Event Engagement:** Organizers want to boost participation and streamline team formation.
* **Communication:** Teams need a central place for chat and coordination.

**The Solution:**
**Find Your Squad** is a platform that enables students and developers to quickly find teammates, join or create teams, and participate in events. It features real-time chat, skill-based discovery, and seamless event management.

---

## ⚙️ Core Algorithm & Architecture

The platform uses a combination of:
- **Skill Matching:** Suggests teams and members based on required and offered skills.
- **Real-Time Messaging:** Enables instant communication within teams and direct messages.
- **Event-Driven Design:** Supports multiple events, each with its own teams and participants.

---

## 🌍 Real-World Scenarios

| Scenario | The Problem | Find Your Squad Solution |
| :--- | :--- | :--- |
| **👩‍💻 Solo Hacker** | Can't find a team for a hackathon. | Browse teams by skills, send join requests, chat with leaders. |
| **🧑‍🤝‍🧑 Team Leader** | Needs a backend dev for their project. | Post requirements, review join requests, manage team. |
| **🎟️ Event Organizer** | Wants to boost engagement and track teams. | Create events, monitor participation, feature teams. |

---

## 🛠️ Tech Stack

* **Frontend:** Next.js 14+ (App Router), TypeScript, Tailwind CSS
* **Backend:** Supabase (Auth, Storage, Database)
* **Messaging:** Real-time chat (Supabase Realtime)
* **Visualization:** Chart.js (for future analytics)
* **Deployment:** Vercel

---

## 🚀 How to Run Locally

1. **Clone the Repository**
	```bash
	git clone https://github.com/Parik-2006/Find_Your_Squad.git
	cd Find_Your_Squad
	```

2. **Install Dependencies**
	```bash
	npm install
	```

3. **Configure Environment**
	- Create a `.env.local` file in the root:
	  ```
	  NEXT_PUBLIC_SUPABASE_URL=your-project-url
	  NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
	  ```

4. **Start the Dev Server**
	```bash
	npm run dev
	```
	Open [http://localhost:3000](http://localhost:3000)

5. **Supabase Setup**
	- Create a project at [Supabase](https://app.supabase.com)
	- Copy your API keys to `.env.local`
	- Run the SQL in `supbase/migrations/` to set up tables and storage

---

## ☁️ Deployment

This project is ready for deployment on **Vercel**.
1. Push code to GitHub.
2. Import repository into Vercel.
3. Vercel auto-detects the Next.js app and environment variables.

---

## 📄 License

This project is for educational and hackathon use.

---

## 🤝 Contributing & Issues

* **Found a bug?** Please [Open a New Issue](https://github.com/Parik-2006/Find_Your_Squad/issues/new) and describe the problem.
* **Want to fix it?** Fork the repo and submit a Pull Request (PR) for review.
