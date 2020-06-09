`motif.js` focuses on new concept : **developer experience**.

We talk a lot about UX, but this concept should be concern code accessibility too; for the sake of maintainability and agility.

The goal of generative patterns frameworks is to produce operational code while keeping its design the more abstract (by using patterns) and its patterns as small in volume as possible.

One way `motif.js` use to answer this problem is to add two layers between developers and code :

1. High-level patterns (ex : `motif.motif`) configuration (framework [patterns] layer)
1. [Intermediate *] Project's patterns configuration (generative patterns layer)
1. Instances content, *"ready-to-be-processed"* code (data layer)

Then, the framework (with given configurations and instances) runs whichever `explorer` has been given in parameter by the host/emulator.

\* In fact all patterns are instances of `motif`, while defining their own instances specifications. (1) is (3), while (2) explicitly holds both the driving logic (1) and its [`motif`] instance nature (3).