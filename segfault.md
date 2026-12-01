# Do NOT press the red button 🚨

[← back home](index.md)

This button runs a C program that dereferences a `NULL` pointer.

**Please do not press it.**

<style>
#boom { display: block; margin: 24px auto; width: 150px; height: 150px; border-radius: 50%; border: 6px solid #5a0000; background: radial-gradient(circle at 35% 30%, #ff6b6b, #d00000 60%, #8a0000); color: #fff; font-family: inherit; font-size: 20px; font-weight: bold; line-height: 1.2; cursor: pointer; box-shadow: 0 8px 0 #5a0000; }
#boom:active { transform: translateY(6px); box-shadow: 0 2px 0 #5a0000; }
#term { display: none; min-height: 150px; margin: 16px 0; padding: 14px; background: #000; border: 1px solid #444; border-radius: 6px; font-family: ui-monospace, Menlo, Consolas, monospace; font-size: 15px; color: #e6e6e6; }
#term .bad { color: #ff5555; font-weight: bold; }
#term .ok { color: #33ff66; }
#tally { text-align: center; }
.shake { animation: shake 0.5s; }
@keyframes shake { 0% { transform: translate(0, 0); } 20% { transform: translate(-14px, 4px); } 40% { transform: translate(12px, -6px); } 60% { transform: translate(-10px, 6px); } 80% { transform: translate(8px, -4px); } 100% { transform: translate(0, 0); } }
</style>

<button id="boom" onclick="boom()">DO NOT<br>PRESS</button>
<div id="term"></div>
<p id="tally">Segfaults caused on this device: <b id="count">0</b></p>

<script>
var n = Number(localStorage.getItem("cse29-segfaults") || 0);
var busy = false;
var msgs = [
  "...just kidding. Nothing actually crashed. 😅",
  "You pressed it AGAIN? Honestly, that is how I debug too.",
  "Fun fact: a real segfault means your program touched memory it does not own, like *NULL.",
  "At this point you are stress-testing me, not the program.",
  "Achievement unlocked: Professional Segfaulter 🏆"
];
document.getElementById("count").textContent = n;
function line(s, c, t) {
  setTimeout(function () {
    var d = document.createElement("div");
    d.textContent = s;
    d.className = c;
    document.getElementById("term").appendChild(d);
  }, t);
}
function boom() {
  if (busy) {
    return;
  }
  busy = true;
  n = n + 1;
  localStorage.setItem("cse29-segfaults", n);
  var term = document.getElementById("term");
  term.textContent = "";
  term.style.display = "block";
  line("$ gcc red_button.c -o red_button", "", 0);
  line("$ ./red_button", "", 500);
  line("Segmentation fault (core dumped)", "bad", 1100);
  setTimeout(function () {
    document.body.classList.add("shake");
    document.getElementById("count").textContent = n;
  }, 1100);
  setTimeout(function () {
    document.body.classList.remove("shake");
  }, 1700);
  line(msgs[Math.min(n, msgs.length) - 1], "ok", 2400);
  setTimeout(function () {
    document.getElementById("boom").innerHTML = "press<br>again?";
    busy = false;
  }, 2500);
}
</script>

<details>
<summary><b>So what <i>is</i> a segfault?</b></summary>
<p>Every program gets its own pieces of memory (the stack, the heap, and so on). A <b>segmentation fault</b> happens when the program tries to read or write an address that is not one of its pieces. The operating system stops the program right away instead of letting it scribble over memory it does not own.</p>
<p>The classic way to get one:</p>
<pre><code>int *p = NULL;
*p = 29;</code></pre>
<p><code>NULL</code> is address 0, and no program is allowed to use address 0, so this crashes every time.</p>
</details>

---

That's the end of the loop! [← back home](index.md) to go around again.
