You can get a localized string by key in your scripts. To do this -  call the method `Localizator.Translate("someKey")`.

```c#
using SimpleLocalization;
using UnityEngine.UI;
using UnityEngine;

public class DynamicText : MonoBehaviour
{
    [SerializeField] private Text someText = null;

    private void Start()
    {
        SetDefaultText();
    }

    private void SetDefaultText()
    {
        someText.text = Localizator.Translate("diamonds");
    }

    public void SetAnotherText()
    {
        someText.text = Localizator.Translate("coins");
    }
}
```