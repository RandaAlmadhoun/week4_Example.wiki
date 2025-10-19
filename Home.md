Welcome to the week4_Example wiki!
<h1 data-start="277" data-end="306">🧱 Observer Pattern Example</h1>
<h2 data-start="308" data-end="322">📘 Overview</h2>
<p data-start="324" data-end="634">This project demonstrates the <strong data-start="354" data-end="381">Observer Design Pattern</strong> implemented in <strong data-start="397" data-end="403">C#</strong>.<br data-start="404" data-end="407">
The purpose of this example is to show how a single object (the <strong data-start="471" data-end="482">Subject</strong>) can automatically notify multiple other objects (the <strong data-start="537" data-end="550">Observers</strong>) when a change occurs — without the subject needing to know their specific details.</p>
<p data-start="636" data-end="652">In this example:</p>
<ul data-start="654" data-end="844">
<li data-start="654" data-end="713">
<p data-start="656" data-end="713"><strong data-start="656" data-end="674"><code data-start="658" data-end="672">CoursePortal</code></strong> acts as the <strong data-start="687" data-end="710">Subject (Publisher)</strong>.</p>
</li>
<li data-start="714" data-end="844">
<p data-start="716" data-end="844"><strong data-start="716" data-end="729"><code data-start="718" data-end="727">Student</code></strong> objects act as the <strong data-start="749" data-end="776">Observers (Subscribers)</strong> who receive updates whenever the portal posts a new announcement.</p>
</li>
</ul>
<p data-start="846" data-end="1021">This pattern illustrates <strong data-start="871" data-end="889">loose coupling</strong> — the portal doesn’t need to know which students are registered, only that all observers should be notified when an update happens.</p>
<hr data-start="1023" data-end="1026">
<h2 data-start="1028" data-end="1049">🎯 Project Purpose</h2>
<p data-start="1051" data-end="1107">The goal of this example is to help students understand:</p>
<ul data-start="1109" data-end="1342">
<li data-start="1109" data-end="1188">
<p data-start="1111" data-end="1188">How to design communication between objects using the <strong data-start="1165" data-end="1185">Observer pattern</strong>.</p>
</li>
<li data-start="1189" data-end="1272">
<p data-start="1191" data-end="1272">How to apply <strong data-start="1204" data-end="1234">object-oriented principles</strong> like abstraction and encapsulation.</p>
</li>
<li data-start="1273" data-end="1342">
<p data-start="1275" data-end="1342">How design patterns help create <strong data-start="1307" data-end="1341">scalable and maintainable code</strong>.</p>
</li>
</ul>
<hr data-start="1344" data-end="1347">
<h2 data-start="1349" data-end="1367">⚙️ Key Features</h2>
<ul data-start="1369" data-end="1665">
<li data-start="1369" data-end="1447">
<p data-start="1371" data-end="1447">Demonstrates <strong data-start="1384" data-end="1413">one-to-many communication</strong> (Publisher–Subscriber concept).</p>
</li>
<li data-start="1448" data-end="1520">
<p data-start="1450" data-end="1520">Uses an <strong data-start="1458" data-end="1471">interface</strong> (<code data-start="1473" data-end="1484">IObserver</code>) to define the observer contract.</p>
</li>
<li data-start="1521" data-end="1601">
<p data-start="1523" data-end="1601">Simple implementation using <strong data-start="1551" data-end="1561">arrays</strong> instead of lists (beginner-friendly).</p>
</li>
<li data-start="1602" data-end="1665">
<p data-start="1604" data-end="1665">Clear, console-based output showing notifications being sent.</p>
</li>
</ul>
<hr data-start="1667" data-end="1670">
<h2 data-start="1672" data-end="1695">🧰 Technologies Used</h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Technology | Purpose
-- | --
C# (.NET) | Programming language used for implementation
Console Application | Provides simple text-based interaction
UML Diagram | Visual representation of the Observer pattern structure

</div></div>
