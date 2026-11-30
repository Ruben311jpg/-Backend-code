# -Backend-code

"""
Words CRUD with users — Python / Flask / SQLite
Register, log in, and create / read / update / delete your own words.

Production (Windows):  waitress-serve --listen=127.0.0.1:8000 palabras:app
Production (Linux):    gunicorn -w 4 -b 0.0.0.0:8000 palabras:app
Development:           python palabras.py
"""
import os
import sqlite3
from functools import wraps
from flask import Flask, request, jsonify, session
from werkzeug.security import generate_password_hash, check_password_hash

app = Flask(__name__)
# Signs the session cookie. In production set the SECRET_KEY environment variable.
app.secret_key = os.environ.get("SECRET_KEY", "dev-secret-change-me")
DATABASE = os.path.join(os.path.dirname(os.path.abspath(__file__)), "palabras.db")


def db():
    conn = sqlite3.connect(DATABASE)
    conn.row_factory = sqlite3.Row
    return conn


# ---------- Create tables on startup ----------
with db() as conn:
    conn.execute("""
        CREATE TABLE IF NOT EXISTS users (
            id            INTEGER PRIMARY KEY AUTOINCREMENT,
            username      TEXT    NOT NULL UNIQUE,
            password_hash TEXT    NOT NULL
        )
    """)
    conn.execute("""
        CREATE TABLE IF NOT EXISTS words (
            id      INTEGER PRIMARY KEY AUTOINCREMENT,
            word    TEXT    NOT NULL,
            user_id INTEGER REFERENCES users(id)
        )
    """)
    # If the words table comes from the older version (no user_id), add the column
    columns = [c["name"] for c in conn.execute("PRAGMA table_info(words)")]
    if "user_id" not in columns:
        conn.execute("ALTER TABLE words ADD COLUMN user_id INTEGER REFERENCES users(id)")


# ---------- Helpers ----------
def body(field):
    """Get a field from the JSON body, trimmed."""
    return str((request.get_json(silent=True) or {}).get(field, "")).strip()


def error(message, status):
    return jsonify(error=message), status


def login_required(view):
    """Decorator: only logged-in users can use the route."""
    @wraps(view)
    def wrapper(*args, **kwargs):
        if "user_id" not in session:
            return error("You must log in first", 401)
        return view(*args, **kwargs)
    return wrapper


def find_word(word_id):
    """Find a word that belongs to the logged-in user."""
    with db() as conn:
        return conn.execute(
            "SELECT * FROM words WHERE id = ? AND user_id = ?", (word_id, session["user_id"])
        ).fetchone()


@app.after_request
def no_cache(resp):
    resp.headers["Cache-Control"] = "no-store"
    return resp


# ---------- Auth: Register ----------
@app.post("/register")
def register():
    username, password = body("username"), body("password")
    if not username or not password:
        return error("Username and password are required", 400)
    if len(password) < 4:
        return error("Password must be at least 4 characters", 400)
    try:
        with db() as conn:
            cur = conn.execute(
                "INSERT INTO users (username, password_hash) VALUES (?, ?)",
                (username, generate_password_hash(password)),   # never store the plain password
            )
    except sqlite3.IntegrityError:                              # UNIQUE constraint failed
        return error("That username is already taken", 409)
    session["user_id"], session["username"] = cur.lastrowid, username   # log in right away
    return jsonify(id=cur.lastrowid, username=username), 201


# ---------- Auth: Log in ----------
@app.post("/login")
def login():
    username, password = body("username"), body("password")
    with db() as conn:
        user = conn.execute("SELECT * FROM users WHERE username = ?", (username,)).fetchone()
    if not user or not check_password_hash(user["password_hash"], password):
        return error("Wrong username or password", 401)
    session["user_id"], session["username"] = user["id"], user["username"]
    return jsonify(id=user["id"], username=user["username"])


# ---------- Auth: Log out ----------
@app.post("/logout")
def logout():
    session.clear()
    return "", 204


# ---------- Auth: Who am I? ----------
@app.get("/me")
def me():
    if "user_id" not in session:
        return error("Not logged in", 401)
    return jsonify(id=session["user_id"], username=session["username"])


# ---------- C: Create ----------
@app.post("/words")
@login_required
def create_word():
    word = body("word")
    if not word:
        return error("Please type a word", 400)
    with db() as conn:
        cur = conn.execute(
            "INSERT INTO words (word, user_id) VALUES (?, ?)", (word, session["user_id"])
        )
    return jsonify(id=cur.lastrowid, word=word), 201


# ---------- R: Read ----------
@app.get("/words")
@login_required
def list_words():
    with db() as conn:
        rows = conn.execute(
            "SELECT id, word FROM words WHERE user_id = ? ORDER BY id", (session["user_id"],)
        ).fetchall()
    return jsonify([dict(r) for r in rows])


# ---------- U: Update ----------
@app.put("/words/<int:word_id>")
@login_required
def update_word(word_id):
    if not find_word(word_id):
        return error(f"Word {word_id} not found", 404)
    word = body("word")
    if not word:
        return error("Please type a word", 400)
    with db() as conn:
        conn.execute("UPDATE words SET word = ? WHERE id = ?", (word, word_id))
    return jsonify(id=word_id, word=word)


# ---------- D: Delete ----------
@app.delete("/words/<int:word_id>")
@login_required
def delete_word(word_id):
    if not find_word(word_id):
        return error(f"Word {word_id} not found", 404)
    with db() as conn:
        conn.execute("DELETE FROM words WHERE id = ?", (word_id,))
    return "", 204


# ---------- Web page ----------
PAGE = """<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Words CRUD</title>
  <style>
    body   { font-family: sans-serif; max-width: 600px; margin: 50px auto; padding: 0 16px; }
    input  { padding: 8px; font-size: 15px; }
    #word  { width: 70%; }
    button { padding: 8px 14px; font-size: 14px; cursor: pointer; }
    table  { width: 100%; border-collapse: collapse; margin-top: 12px; }
    th, td { border: 1px solid #ccc; padding: 8px; text-align: left; }
    th     { background: #f0f0f0; }
    td.actions { width: 150px; white-space: nowrap; }
    #msg   { margin-top: 10px; min-height: 20px; }
    .ok    { color: green; }
    .error { color: #c00; }
    #status { color: #666; font-size: 13px; }
    #auth input { display: block; width: 100%; box-sizing: border-box; margin-bottom: 10px; }
    #userbar { display: flex; justify-content: space-between; align-items: center; }
    .hidden { display: none; }
  </style>
</head>
<body>

  <!-- Shown when NOT logged in -->
  <section id="auth" class="hidden">
    <h1>Welcome</h1>
    <form id="authForm">
      <input id="username" placeholder="Username" autocomplete="username" required>
      <input id="password" placeholder="Password" type="password" autocomplete="current-password" required>
      <button id="loginBtn">Log in</button>
      <button id="registerBtn" type="button">Register</button>
    </form>
  </section>

  <!-- Shown when logged in -->
  <section id="app" class="hidden">
    <div id="userbar">
      <span>Logged in as <b id="who"></b></span>
      <button id="logoutBtn" type="button">Log out</button>
    </div>

    <h1>Create</h1>
    <form id="form">
      <input id="word" placeholder="Type a word..." required>
      <button>Save</button>
    </form>

    <h2>Data</h2>
    <div id="status">Loading...</div>
    <table>
      <thead><tr><th>ID</th><th>Word</th><th>Actions</th></tr></thead>
      <tbody id="rows"></tbody>
    </table>
  </section>

  <div id="msg"></div>

  <script>
    const API = "/words";
    const $ = (id) => document.getElementById(id);
    let editingId = null;          // while editing a row, auto-refresh is paused
    let timer = null;

    function show(text, ok = true) {
      $("msg").textContent = text;
      $("msg").className = ok ? "ok" : "error";
    }

    async function api(url, options = {}) {
      const res = await fetch(url, {
        cache: "no-store",
        headers: { "Content-Type": "application/json" },
        ...options,
      });
      const data = res.status === 204 ? null : await res.json();
      if (res.status === 401 && url.startsWith(API)) showAuth();   // session expired
      if (!res.ok) throw new Error(data?.error || `HTTP ${res.status}`);
      return data;
    }

    function button(text, onClick) {
      const b = document.createElement("button");
      b.textContent = text;
      b.type = "button";
      b.onclick = onClick;
      return b;
    }

    // ---------- Switch between screens ----------
    function showAuth() {
      clearInterval(timer);
      $("app").classList.add("hidden");
      $("auth").classList.remove("hidden");
      $("username").focus();
    }

    function showApp(username) {
      $("who").textContent = username;
      $("auth").classList.add("hidden");
      $("app").classList.remove("hidden");
      $("word").focus();
      load();
      clearInterval(timer);
      timer = setInterval(load, 2000);    // refresh every 2 seconds
    }

    // ---------- Register / Log in / Log out ----------
    async function authenticate(path) {
      const credentials = { username: $("username").value, password: $("password").value };
      try {
        const user = await api(path, { method: "POST", body: JSON.stringify(credentials) });
        $("authForm").reset();
        show(path === "/register" ? `Account created. Welcome, ${user.username}!` : `Welcome back, ${user.username}!`);
        showApp(user.username);
      } catch (err) { show(err.message, false); }
    }

    $("authForm").onsubmit = (e) => { e.preventDefault(); authenticate("/login"); };
    $("registerBtn").onclick = () => {
      if ($("authForm").reportValidity()) authenticate("/register");
    };
    $("logoutBtn").onclick = async () => {
      await api("/logout", { method: "POST" });
      show("You have logged out");
      showAuth();
    };

    // ---------- R: Read and draw the table ----------
    async function load() {
      if (editingId !== null) return;
      try {
        const words = await api(API);
        const tbody = $("rows");
        tbody.innerHTML = "";
        for (const w of words) {
          const tr = document.createElement("tr");
          const tdId = document.createElement("td");
          const tdWord = document.createElement("td");
          const tdActions = document.createElement("td");
          tdId.textContent = w.id;
          tdWord.textContent = w.word;      // textContent: shown as text, never as HTML
          tdActions.className = "actions";
          tdActions.append(
            button("Edit", () => startEdit(w, tdWord, tdActions)), " ",
            button("Delete", () => remove(w)),
          );
          tr.append(tdId, tdWord, tdActions);
          tbody.appendChild(tr);
        }
        if (!words.length) tbody.innerHTML = "<tr><td colspan='3'>No data yet</td></tr>";
        $("status").className = "";
        $("status").textContent = `${words.length} word(s) · updated at ${new Date().toLocaleTimeString()}`;
      } catch (err) {
        $("status").className = "error";
        $("status").textContent = "Cannot load data: " + err.message;
      }
    }

    // ---------- C: Create ----------
    $("form").onsubmit = async (e) => {
      e.preventDefault();
      try {
        const data = await api(API, { method: "POST", body: JSON.stringify({ word: $("word").value }) });
        show(`"${data.word}" saved with id ${data.id}`);
        $("word").value = "";
      } catch (err) { show(err.message, false); }
      $("word").focus();
      load();
    };

    // ---------- U: Update (edit the row in place) ----------
    function startEdit(w, tdWord, tdActions) {
      editingId = w.id;
      const input = document.createElement("input");
      input.value = w.word;
      tdWord.replaceChildren(input);
      input.focus();

      const save = async () => {
        try {
          await api(`${API}/${w.id}`, { method: "PUT", body: JSON.stringify({ word: input.value }) });
          show(`Word ${w.id} updated to "${input.value.trim()}"`);
        } catch (err) { show(err.message, false); }
        editingId = null;
        load();
      };
      const cancel = () => { editingId = null; load(); };

      input.onkeydown = (e) => {
        if (e.key === "Enter") save();
        if (e.key === "Escape") cancel();
      };
      tdActions.replaceChildren(button("Save", save), " ", button("Cancel", cancel));
    }

    // ---------- D: Delete ----------
    async function remove(w) {
      if (!confirm(`Delete "${w.word}"?`)) return;
      try {
        await api(`${API}/${w.id}`, { method: "DELETE" });
        show(`"${w.word}" deleted`);
      } catch (err) { show(err.message, false); }
      load();
    }

    // ---------- On page load: am I already logged in? ----------
    fetch("/me", { cache: "no-store" })
      .then((res) => (res.ok ? res.json() : null))
      .then((user) => (user ? showApp(user.username) : showAuth()));
  </script>
</body>
</html>"""


@app.get("/")
def home():
    return PAGE


if __name__ == "__main__":
    app.run(debug=True)
