TODO: Explain what the dispatcher system actually is. Is it related to the D20 rule set? What does it do?

### Dispatcher Types:

0x01 - Condition OnApply
0x03 - Condition Guard (checks this before applying condition)
0x1F - Radial Menu Option Builder (e.g. for class abilities, craft stuff, etc)<br>
0x24 - Class ability check (key is class ability index starting from 4Bh); checks this when you attempt to execute the Radial menu option.<br>
0x25 - Class ability execute (key is class ability index starting from 4Bh)<br>
0x26 - Class ability sthg??