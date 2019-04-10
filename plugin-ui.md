# DotFeather.UI

DotFeather UI は、DotFeather ゲームウィンドウに UI を表示する為のツールキットを含むプラグインです。

```cs
using DotFeather;
using DotFeather.UI;

public class Example : GameBase
{
    // コンストラクタ略

    private UIButton button;
    private UILabel label;
    private UITextBox textBox;

    protected override void OnLoad(object sender, EventArgs e)
    {
        var ui = new UIForm();

        label = new Label();
        textBox = new TextBox();
        button = new Button("表示");

        textBox.Location = new Vector(16, 16);
        textBox.Size = new Vector(16, 128);
        button.Location = new Vector(152, 16);
        label.Location = new Vector(16, 48);

        // EventHandler を使う方式
        button.Click += (sender, e) => 
        {
            label.Text = textBox.Text;
        };

        ui.Add(label);
        ui.Add(textBox);
        ui.Add(button);

        Root.Add(ui);
    }

    protected override void OnUpdate(object sender, DFEventArgs e)
    {
        // プロパティを取得する方式
        switch (button.Phase)
        {
            case ButtonPhase.First:
                Console.WriteLine("MouseDown");
                break;
            case ButtonPhase.Last:
                Console.WriteLine("MouseUp");
                break;
        }
    }

}
```