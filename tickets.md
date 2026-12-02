# Tickets

Fill in one section per ticket. Write the hypothesis BEFORE you run the command that tests it.

## shop.clippy.test

- Symptom: shop.clippy.test couldnt be resolved
- My hypothesis: the hostname was missing from the host list
- Command that proved it, and what it showed: getent hosts shop.clippy.tests returned nothing, proving that hostname wasnt proerl configd
- Cause: the shop.clippy.tests was missing from etc/hosts
- Fix: added 127.0.01 shop.clippy to etc/hosts 

## blog.clippy.test

- Symptom: "connection refused" when trying to reach the Blogs backend at 127.0.0.1:9112
- My hypothesis: gateway connected at wrong port
- Command that proved it, and what it showed: sudo ss-ltnp, porrt 9122 wa not listening, and backend was listening somewhere else. Catting the routes.conf showed incorrect upsteap port int the route for Blog
- Cause: Blog route pointed to wrong part
- Fix: changed the upsteam port to match the backend listening port (9102)

## reports.clippy.test

- Symptom: Reports timed out and returned 504 error
- My hypothesis:the gateway has some form of ADHD and didnt focus long enough to listen to the backend's reply
- Command that proved it, and what it showed: time curl on reports.clippy.test 504 returned after only 2 seconds
- Cause:timeout was set to 2 seconds, but backend needs 4 to respond
- Fix (now), and the better long-term fix: NOW: make backend bit bigger than 4 seconds (set = 6), LATER: Investigate why backend takes long, maybe cache the reports? 

## admin.clippy.test

- Symptom: "Connection Refused"when reaching the 127.0.0.2:9104
- My hypothesis: that 2 is looking very sus. Pattern wise, the port was always 127.0.0.1
- Command that proved it, and what it showed: That 2 was sus, it should be just a 1
- Cause: Admin backend listing had the 2 as a typo
- Fix, and why not 0.0.0.0: replace the 2 with a 1. Exposing it to the whole network would be a VERY BAD IDEA
