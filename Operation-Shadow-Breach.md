Step 1: OSINT: Current version of Apache: 2.4.49

Step 4: Ip: 192.168.2.103, Ports: port 22, OpenSSH

Step 5: Username: arodriguez

Step 6: Decrypted text: Cqrwt-Lxuunlc-Yajlcrlju-Knbc-Proc --> Think-Collect-Practical-Best-Gift

Find Restricted File Path: /internal/docs/risk_acceptance_form.txt

Attack: CVE-2021-41773


            Reflection:


1. Describe the complete attack path you took from initial reconnaissance to gaining SSH access. What were the critical steps?

We first found the current version of Apache, then we found the IP address, then we found the Username and Password, then we went into the terminal to access the restricted files. Each step was critical to finding all the information.

2. If you were TechNova's security team, at which stage do you think you could you have detected this attack? How?

Stage 4 at nmap, because it is very loud and easy to be detected by those protecting the information0.

3. Rate the severity of the Apache 2.4.49 vulnerability on a scale of 1-10. Justify your rating using CVSS scores and business and context.

I would rate it a 10 because of it's simplicity and ease of access. The ability to access any directory just by changing the url address is extremely powerful, and is extremely simplistic.

4. After reading the risk acceptance form, explain WHY TechNova chose to keep the vulnerable server running instead of patching it immediately? 

They wanted to wait until the next contract renewal to ensure compatibility.

5. Do you agree or dis/ w/ TechNova's decision? Support your answer with specific reasoning about business 

Overall, I would agree with what they did. Upgrading now would break compatibility, and with potential loss of millions and a client going to the competitor, it is reasonable to wait a few months. 