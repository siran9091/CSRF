# CSRF
CSRF is an attack where a victim’s browser is tricked into making an authenticated request to a trusted application without their consent.

Attack:

User visits malicious site:
<form action="https://bank.com/transfer" method="POST">
  <input type="hidden" name="amount" value="1000">
  <input type="hidden" name="toAccount" value="attacker">
</form>

<script>
  document.forms[0].submit();
</script>

👉 Browser automatically sends:

session cookie
authenticated request

💥 Result: Money transferred without user knowing
