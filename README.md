# CS 305 Software Security
**Zachary Russo**

For my portfolio, I chose my Artemis Financial Vulnerability Report from Project One.

# Who was the client, and what did they need?
Artemis Financial is a consulting company that helps customers plan for savings, retirement, investments, and insurance. The company wanted to modernize its web application and protect customer information. My task was to review its REST API, identify security issues, and recommend ways to fix them.

# What did I do well, and why does secure coding matter?
I think I did a good job of explaining how a small mistake in the code could affect a customer. For example, I noticed that the deposit method in customer.java accepted negative numbers. If someone entered a deposit of $50 as -50, the method would subtract $50 from the balance. For a financial company, keeping account balances accurate is just as important as keeping customer information private. Catching mistakes like this early can save the company time and money and help it keep its customers trust.

# What was challenging about the assessment?
The hardest part for me was making sense of the OWASP Dependency-Check report. It listed 252 findings across 11 vulnerable dependencies. Some vulnerabilities appeared more than once, which brought the number of unique vulnerability IDs down to 147. Once I understood why those numbers were different, it was easier to organize the findings by library and figure out what needed a closer look.

# How did I approach adding layers of security?
In Project One, I recommended several changes that would work together. For example, I found the database login information written directly in DocData.java, and the application was using the MySQL root account. I recommended moving the credentials out of the code, changing the exposed password, and giving the application its own account with limited permissions. That way, even if someone got the new password, the account would limit what they could do.

In the future, I’d use a dependency scan along with a manual code review. To decide what to fix first, I’d look at how serious each issue is, whether someone could reach the affected code through the API, and what customer data would be at risk.

# How did I check that the application worked after refactoring?
Project One focused on finding issues and recommending fixes. I did the refactoring in Project Two, where I configured HTTPS and added a checksum. I ran the Spring Boot application, checked the console for errors, and opened the HTTPS endpoint in my browser to make sure it returned the checksum. I also ran OWASP Dependency-Check on the refactored project and reviewed the report for potential issues. If I did this again, I’d save the original report before making changes so I could compare the two scans side by side.

# What tools and practices would I use again?
I’d use Eclipse, Maven, and the OWASP Dependency-Check plug-in again. One habit I’d keep is writing down the file name, line number, and suggested fix for each issue as I review the code. It made it much easier to go back and find the exact code I was referring to when I wrote my mitigation plan.

# What would I show a future employer?
I’d show an employer the manual review and mitigation plan from my report. I’d walk them through the deposit example and explain how I’d test the fix. I’d try a positive amount, zero, and a negative amount, then check that only the positive deposit changed the balance. I think that example shows how I can take a financial rule and turn it into a specific test for the software.
