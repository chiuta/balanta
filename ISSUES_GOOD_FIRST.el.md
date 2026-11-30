# Καλές πρώτες εργασίες

[English](ISSUES_GOOD_FIRST.md) · [Română](ISSUES_GOOD_FIRST.ro.md) · [Français](ISSUES_GOOD_FIRST.fr.md) · [Italiano](ISSUES_GOOD_FIRST.it.md) · [Español](ISSUES_GOOD_FIRST.es.md) · [Português](ISSUES_GOOD_FIRST.pt.md) · [Deutsch](ISSUES_GOOD_FIRST.de.md) · [Magyar](ISSUES_GOOD_FIRST.hu.md) · [Українська](ISSUES_GOOD_FIRST.uk.md) · [Romani čhib](ISSUES_GOOD_FIRST.rmy.md) · [Türkçe](ISSUES_GOOD_FIRST.tr.md) · [Qırımtatarca](ISSUES_GOOD_FIRST.crh.md) · [Русский](ISSUES_GOOD_FIRST.ru.md) · [Српски](ISSUES_GOOD_FIRST.sr.md) · [Slovenčina](ISSUES_GOOD_FIRST.sk.md) · [Български](ISSUES_GOOD_FIRST.bg.md) · [Hrvatski](ISSUES_GOOD_FIRST.hr.md) · **Ελληνικά** · [ייִדיש](ISSUES_GOOD_FIRST.yi.md) · [Čeština](ISSUES_GOOD_FIRST.cs.md) · [Polski](ISSUES_GOOD_FIRST.pl.md) · [Հայերեն](ISSUES_GOOD_FIRST.hy.md) · [Русиньскый язык](ISSUES_GOOD_FIRST.rue.md) · [Shqip](ISSUES_GOOD_FIRST.sq.md) · [Македонски](ISSUES_GOOD_FIRST.mk.md) · [Esperanto](ISSUES_GOOD_FIRST.eo.md) · [Latina](ISSUES_GOOD_FIRST.la.md)

- [ ] Αναθεώρηση από φυσικούς ομιλητές των 12 ουγγρικών prompts και των 10 prompts μετάφρασης (RO→EN, EN→RO): διατύπωση, σημειώσεις αναφοράς και επιλογή ιδιωματισμών
- [ ] Επανέλεγχος των γεγονότων των 22 prompts πολιτισμού απέναντι στις πηγές τους, προσθήκη δεύτερης πηγής σε καθένα και επισήμανση των γεγονότων που μπορεί να αλλάξουν με τον χρόνο
- [ ] Προσθήκη 20 ρουμανικών prompts για την κατηγορία `law` (συνταγματικά βασικά, δικαιώματα καταναλωτή, συμβάσεις) με σημειώσεις αναφοράς και επίσημες πηγές
- [ ] Προσθήκη 20 ρουμανικών prompts για την κατηγορία `science` (φυσική, χημεία, βιολογία, μαθηματικά) με επαληθευμένες απαντήσεις αναφοράς
- [ ] Προσθήκη prompts `creative` (σύντομο κείμενο, ομοιοκαταληξία, ύφος) των οποίων οι σημειώσεις αναφοράς δηλώνουν σαφή κριτήρια κρίσης και που δεν ζητούν αναπαραγωγή προστατευόμενων έργων
- [ ] Προσθήκη prompts `code` (σύντομες εργασίες Python και JavaScript με ρουμανικά σχόλια) των οποίων οι σημειώσεις αναφοράς περιλαμβάνουν δοκιμή που ελέγχει την απάντηση
- [ ] Προσθήκη συνόλων prompts σε γαλλικά, γερμανικά, ιταλικά, ισπανικά ή πορτογαλικά για τις κατηγορίες που ταιριάζουν (η διεπαφή και το σχήμα δέχονται ήδη αυτές τις γλώσσες)
- [ ] Γράψτε το `scripts/agreement.py`: όταν δύο άτομα ψηφίζουν τα ίδια ζεύγη, αναφέρει τη συμφωνία τους (kappa του Cohen) και τα ζεύγη όπου διαφέρουν, με δοκιμές σε ένα μικρό παράδειγμα
- [ ] Γράψτε ένα βοηθητικό script που μετατρέπει την έξοδο ενός τοπικού εκτελεστή μοντέλων σε `answers.jsonl` (χωρίς κλειδιά API στο αποθετήριο, χωρίς κλήσεις δικτύου από τη σελίδα)
- [ ] Προσθήκη bootstrap πάνω στα prompts (όχι μόνο πάνω στις ψήφους) στα `src/engine.mjs` και `scripts/rank.py`, εμφάνιση και των δύο διαστημάτων στα αποτελέσματα και δοκιμή ότι τα δύο προγράμματα συμφωνούν

Δημιουργήστε τα όλα στο GitHub με `scripts/create_issues.sh` (χρειάζεται το CLI `gh`).
