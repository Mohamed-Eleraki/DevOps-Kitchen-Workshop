# _#week_twentysix_ - Forward Proxy On AWS
## _Forward Proxy on AWS and prove the difference between Forward Proxy and Nat Gateway_

<br>

**_duration: 1 week_**  
<br>

FrogTech company wants its private servers to have **no direct internet access**. Every outbound request must pass through one controlled gateway that filters, logs, and caches the traffic. The security team wants proof that the private instances can only reach approved destinations, and that everything else is blocked and recorded.

You're requested to build this in a lab using **Squid** as a forward proxy. Everything is built manually from the AWS Console and over SSH, so you can see every component being configured. Consider the following requirement specifications:

1. Create one VPC `10.0.0.0/16` with:
    - One public subnet (`10.0.0.0/24`), an Internet Gateway, and a default route to it.
    - One private subnet (`10.0.1.0/24`) with **no** route to the internet (local route only) and **no NAT Gateway** _i.e. avoiding high cost._
2. All instances are Ubuntu Server (22.04 or newer).
3. `fwd-proxy` (public subnet): runs **Squid** on port `3128`.
4. `backend-1` and `backend-2` (private subnet): a simple web app that returns its own hostname and private IP, so you can see which server answered.

<br>

**Forward proxy requirements**

- The backends must reach the internet **only** through Squid (`http_proxy` / `https_proxy` set to `http://<fwd-proxy-private-ip>:3128`).
- Squid accepts connections only from `10.0.1.0/24`.
- Squid allows only an allowlist of domains: the Ubuntu package mirrors (so the private instances can run `apt`) Everything else is denied.
- Squid keeps an access log, and caching is enabled for plain-HTTP responses.

<br>

**Verification**

After building, prove the following and attach screenshots or command output:

1. **Forward proxy blocks direct access:** from `backend`, `curl google.com fails without the proxy.
2. **Forward proxy allows controlled access:** with the proxy variable set, an allowlisted site works and a non-allowlisted site returns `403` (`TCP_DENIED` in the Squid log).
3. **Logging:** show `/var/log/squid/access.log` with entries from the client's private IP.
4. **Caching:** request the same plain-HTTP URL twice and show `TCP_MISS` then `TCP_HIT` in the log.

<br>

**Bonus**
- Build an architecture diagram of the deployment resources, including the request and response paths.
- Build a personal document consisting of what you learned with deep details and resources _i.e. this will assist you to get back and refresh your knowledge later._
- Write a Bash script that installs and configures Squid on a fresh instance, so the setup can be repeated in one command. 

<br>

### **References:**

- [Squid configuration reference](http://www.squid-cache.org/Doc/config/): ACLs, `http_access`, caching, and logs
- [Squid Wiki: Configuration Examples](https://wiki.squid-cache.org/ConfigExamples): ready-made ACL and caching examples
- [NAT Gateway vs Forward Proxy: Squid Setup on AWS](https://omar-blogs.hashnode.dev/aws-nat-gateway-vs-forward-proxy-understanding-the-difference-and-building-a-squid-forward-proxy-on-aws)]
