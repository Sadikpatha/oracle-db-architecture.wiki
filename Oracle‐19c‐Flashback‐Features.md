Oracle 19c - Flashback Table
Chapter 1
What is Flashback Table?

Flashback Table Oracle Database का एक feature है जिसकी मदद से किसी एक Table को उसके पुराने समय (Past Time) में वापस लाया जा सकता है।

अगर किसी user ने गलती से DELETE, UPDATE या TRUNCATE (कुछ मामलों को छोड़कर) जैसी operation कर दी हो, तो Flashback Table की मदद से table को पुराने data के साथ restore किया जा सकता है।


Flashback Database
Chapter 2
What is Flashback Database?

Flashback Database Oracle का एक recovery feature है जो पूरे Database को किसी पुराने समय (Point in Time), SCN या Restore Point पर वापस ले जाता है।

यदि किसी DBA या Developer से बड़ी गलती हो जाए (जैसे गलत script चलाना), तो backup restore करने की बजाय Flashback Database का उपयोग करके database को जल्दी recover किया जा सकता है।


Why Do We Use Flashback Database?

Flashback Database का उपयोग तब करते हैं जब:

गलती से बहुत सारे records update हो गए।
गलती से tables delete हो गईं।
Testing के बाद database को पुरानी स्थिति में लाना हो।
Logical corruption हो गई हो।
Backup restore में बहुत समय लगता हो।



