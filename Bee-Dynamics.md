On this page, we'll describe the various effects that have been implemented to affect bee populations each turn. If you'd like to propose a new effect, open an issue describing what you want to do, and send a pull request with your implementation; once that's merged, add describe your new effect here.

 - **Base Bee Spawn Rate**: every forest tile spawns one new bee of each type, every turn. Governing function: `baseBeeSpawning`.
 - **Forest Edge Effects**: forests tiles adjacent to grasslands or crop are less healthy than deep, undisturbed woods; as a result, bee populations in these forest edge tiles decline at varying rates each turn. Governing function: `forestEdgeEffect.`
