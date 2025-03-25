<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Overview</h1>
<p>This week, we focused on password cracking techniques using John the Ripper (JtR) and Hashcat on a simulated network environment. The goal was to extract password hashes from a Linux server and attempt to crack them using various tools. The process also involved understanding the format of the <code inline="">/etc/passwd</code> and <code inline="">/etc/shadow</code> files, identifying hashing algorithms, and using utilities like <code inline="">unshadow</code> to make password hashes compatible with cracking tools.</p>
<h1>Lab Activities</h1>
<h2><strong>Accessing Target System and Gathering Hashes</strong></h2>
<p>We began by accessing the target system <code inline="">bios.shire.local (10.0.5.21)</code>. The objective was to retrieve the last three entries from both the <code inline="">/etc/passwd</code> and <code inline="">/etc/shadow</code> files. As root, the following commands were executed:</p>
<h3><strong>Command to retrieve entries from <code inline="">/etc/passwd</code></strong></h3>
<pre><code>tail -n 3 /etc/passwd
</code></pre>
<h3><strong>Command to retrieve entries from <code inline="">/etc/shadow</code></strong></h3>
<pre><code>tail -n 3 /etc/shadow
</code></pre>
<p>Both files were copied to a <code inline="">week6</code> directory on Kali for further processing and saved as:</p>
<ul>
<li>
<p><code inline="">etc_passwd.txt</code></p>
</li>
<li>
<p><code inline="">etc_shadow.txt</code></p>
</li>
</ul>
<h2><strong>Hashing Algorithm Identification</strong></h2>
<p>The entries from the <code inline="">/etc/shadow</code> file revealed that the hashes started with <code inline="">$6$</code>, indicating the use of the <strong>SHA512 hashing algorithm</strong>. This algorithm is commonly used for secure password hashing with salting and multiple rounds of hashing to make brute-force attacks more difficult.</p>
<h2><strong>Analyzing User Galadriel's Entry</strong></h2>
<p>The <code inline="">/etc/shadow</code> entry for <code inline="">Galadriel</code> was as follows:</p>
<pre><code>$6$poPWvLT/CfA/sxS/$lHbu1oMqRV2aM18fkFPbJw25U2.POqhonSmaUpbzPIPVKl2IxS86Qq8q9v3fYu5Y6qlWwbmqekbL3g1vtPmlQ/:19143:0:99999:7:::
</code></pre>
<ul>
<li>
<p><strong>Salt:</strong> <code inline="">$poPWvLT/CfA/sxS/</code></p>
</li>
<li>
<p><strong>Hashed Salt+Password:</strong> <code inline="">lHbu1oMqRV2aM18fkFPbJw25U2.POqhonSmaUpbzPIPVKl2IxS86Qq8q9v3fYu5Y6qlWwbmqekbL3g1vtPmlQ/</code></p>
</li>
</ul>
<h2><strong>Using <code inline="">unshadow</code> Utility with John the Ripper (JtR)</strong></h2>
<p>The <code inline="">unshadow</code> utility is used to combine the contents of <code inline="">/etc/passwd</code> and <code inline="">/etc/shadow</code> files into a single file that can be processed by JtR.</p>
<h3><strong>Command to unshadow files</strong></h3>
<pre><code>unshadow etc_passwd.txt etc_shadow.txt &gt; unshadowed.txt
</code></pre>
<h3><strong>Cracking the Password with JtR</strong></h3>
<pre><code>john --wordlist=/usr/share/wordlists/rockyou.txt unshadowed.txt
</code></pre>
<p>The above command uses the popular <code inline="">rockyou.txt</code> wordlist for cracking.</p>
<h2><strong>Using Hashcat for Cracking</strong></h2>
<p>Hashcat is another powerful password-cracking tool. The following command was used to crack the hashes:</p>
<h3><strong>Command to run Hashcat</strong></h3>
<pre><code>hashcat -m 1800 -a 0 -o cracked.txt etc_shadow.txt /usr/share/wordlists/rockyou.txt
</code></pre>
<ul>
<li>
<p><code inline="">-m 1800</code> indicates SHA512 hashing algorithm.</p>
</li>
<li>
<p><code inline="">-a 0</code> specifies a dictionary attack.</p>
</li>
<li>
<p><code inline="">-o</code> specifies the output file where cracked hashes will be saved.</p>
</li>
</ul>
<h2><strong>Password Loot Table</strong></h2>

USER | PASSWORD | SERVICE
-- | -- | --
bilbo | Rivendell107 | httpd
bilbo.baggins | Frodo2013 | ssh
samwise | SamwiseGamgee19 | httpd
samwise.gamgee | Mallorn79 | ssh
pippin | adminPippin | httpd
peregrin.took | 28Peregrin | ssh
frodo | 1Brandywine | httpd
gandalf.grey | gandalfrockyou | ssh
boromir | BoRomir200Z | ssh
galadriel | galadrielarwen111 | ssh


<h2><strong>Reflection</strong></h2>
<p>This lab provided valuable experience with <code inline="">John the Ripper</code> and <code inline="">Hashcat</code>, demonstrating the differences in their approaches to password cracking. The use of <code inline="">unshadow</code> was essential in preparing the password hashes for JtR, and Hashcat’s flexibility in specifying hash types makes it a highly efficient tool.</p>
<p>Understanding the hash format <code inline="">$6$</code> was crucial in making sure the tools were used correctly. Going forward, I feel more confident in utilizing these tools for password cracking and expanding my knowledge with more complex attacks.</p></body></html><!--EndFragment-->
</body>
</html>