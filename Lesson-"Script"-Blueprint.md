# Lesson "Script" Blueprint

Alle Aufgaben Scripts sollten gleich aufgebaut sein:

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class Lesson1 : MonoBehaviour
{
    #region Variablen defintion
    public ItemCollection itemCollection;
    private WaitForSeconds wait;
    #endregion

    /* Your code starts here ... */

    /* Your code ends here ... */

    private void HamsterEigenschaften()
    {
        /* Your code starts here ... */

        /* Your code ends here ... */
    }

    private IEnumerator HamsterBewegung()
    {
        #region Variablen defintion
        wait = new WaitForSeconds(HamsterGameManager.hamsterGameSpeed);
        yield return new WaitForSeconds(1.5f);

        HamsterEigenschaften();
        Territory.GetInstance().UpdateHamsterPosition();
        yield return wait;
        #endregion

        /* Your code starts here ... */

        /* Your code ends here ... */
    }


    #region Methoden
    private void Start()
    {
        base.StartCoroutine(HamsterBewegung());
    }

    private void Update()
    {
        // Refresh the gamespeed each frame
        wait = new WaitForSeconds(HamsterGameManager.hamsterGameSpeed);
    }
    #endregion
}
```

Die Bereiche mit ```/* Dein Code startet hier ... */``` und ```/* Dein Code endet hier ... */``` sind die Bereiche, indenen die Teilnehmer*innen später ihre Lösungen schreiben sollten.