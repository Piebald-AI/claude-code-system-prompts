<!--
name: "Data: Message Batches API reference — C#"
description: "Shows how to create and poll a Message Batch in C# and stream its success and error results"
ccVersion: "2.1.337"
-->
# Message Batches - C#

## Message Batches API

```csharp
using System;
using System.Linq;
using System.Threading.Tasks;
using Anthropic;
using Anthropic.Models.Messages;
using Anthropic.Models.Messages.Batches;

AnthropicClient client = new();

var batch = await client.Messages.Batches.Create(new BatchCreateParams
{
    Requests =
    [
        new()
        {
            CustomID = "req-1",
            Params = new()
            {
                Model = "{{OPUS_ID}}",
                MaxTokens = 1024,
                Messages = [new UserMessageParam { Content = "Hello" }],
            },
        },
    ],
});

while (batch.ProcessingStatus != "ended")
{
    await Task.Delay(TimeSpan.FromSeconds(60));
    batch = await client.Messages.Batches.Retrieve(batch.ID);
}

// The results method is ResultsStreaming; there is no Results. Results can come in any order.
await foreach (var item in client.Messages.Batches.ResultsStreaming(batch.ID))
{
    if (item.Result.TryPickSucceeded(out var ok))
    {
        foreach (var text in ok.Message.Content.Select(b => b.Value).OfType<TextBlock>())
        {
            Console.WriteLine($"{item.CustomID}: {text.Text}");
        }
    }
    else if (item.Result.TryPickErrored(out var failed))
    {
        Console.WriteLine($"{item.CustomID}: {failed.Error.Error.Type.Raw()}");
    }
}
```

`item.Result` also has `TryPickCanceled` and `TryPickExpired`.
