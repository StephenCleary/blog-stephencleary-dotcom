---
layout: post
title: "Runtime Async"
description: "About the runtime async in C# 11 and newer."
---

This post is part of the [2026 C# Advent calendar](https://csadvent.christmas): two C# posts a day, December 1–25.

I've been asked several times to blog about the Runtime Async feature in C# that recently became generally available. Here you go!

## Using Async

Most of my writing is about _using_ `async`. That is, I describe how developers should think about asynchornous code, and how to write it, developing best practices and avoiding pitfalls along the way. My blog is notably short on the details of how `async` is _implemented_. In my talks I will usually hand-wave it away a bit, stating that the compiler splits the `async` method at its `await` points and generates a state machine so that the method can be resumed.

I've never gone into the gritty details. If people express an interest, I usually refer them to [Jon Skeet's excellent "eduasync" series](https://codeblog.jonskeet.uk/2011/05/08/eduasync-part-1-introduction/) or encourage them to use [ILSpy](https://github.com/icsharpcode/ilspy), [DotPeek](https://www.jetbrains.com/decompiler/), or similar decompilers (with the language level set to a pre-`async` version) to see the results themselves.

One reason I've done this is because I'm lazy. It was obvious right from the very beginning of `async` that the details of the compiler transformation are subject to change. Indeed, they have changed; every major release of the compiler since then has brought performance improvements (and particularly allocation improvements) to the state machine generation code. And I'm lazy: I would just rather not write blog posts that have to be brought up to date later. Even if I never brought them up to date, I would know that they are out of date and that would just bug me. From my earliest MSDN articles on the subject, to this blog, and my book; I've tried my best to avoid details that I thought were likely to require revisions. I did _not_ want to write "Async C# for VS2012", "Async C# for VS2013", "Async C# for VS2015", and so on. I'd rather write one book that stood the test of time, thank you very much.

Though, in retrospect, perhaps yearly editions would have been more profitable...

Back to the point: I've avoided diving into the details of `async` implementations since those details can change, choosing instead to focus on how developers should _use_ `async`.

With this perspective, Runtime Async is in an interesting position: I (almost) don't have anything to say. The whole point of Runtime Async is that you _don't_ have to change how you write code. There is just one minor effect: in the "should I use `Task` or `ValueTask`" question, Runtime Async tips the balance just _slightly_ towards `Task`. Other than that, Runtime Async makes absolutely no difference in how you write code.

Thus, normally, Runtime Async would not really earn a spot on my blog. Yet here you are, reading a blog post about Runtime Async (allegedly, if I ever get to the point). The fact is that I'm considered something of a secondary authority on async (the primary authority of course being Stephen Toub), so I do feel as though I should say something on the subject.

## Using Runtime Async

Runtime Async was introduced in .NET 10 as a preview feature. To be honest, I didn't even use it. I tend not to use preview features in general (the Async CTP being a notable exception). I monitored the development of Runtime Async sufficiently to ensure that there were no _usage_ changes, and then I ignored it. It is a performance optimization, and it would come when it would come.

As of the time of this writing, .NET 11 was just released, and Runtime Async is included in .NET 11; the BCL in particular is compiled with Runtime Async. However, Runtime Async is not on by default for your own code; you have to opt-in to the feature. This is because there are edge cases where Runtime Async is not quite as fast as the state machines (which - in spite of being more complex - have the benefit of a decade and a half of optimization work already done).

You may be wondering whether you _should_ use Runtime Async. I would say probably yes. I haven't seen any show-stopping performance issues with Runtime Async myself. I expect any performance issues will be ironed out by the time .NET 12 ships and Runtime Async will be on for everyone by default in that version.

FYI, code compiled with Runtime Async works just fine calling code compiled without it, and vice versa. It is fully forward and backward compatible.

## What Async Does

Before diving into Runtime Async, let's review what `async` did before it came along. The [OG post]({% post_url 2012-02-02-async-and-await %}) is still relevant in terms of _usage_, but let's peek a bit more into the implementation.

As I say in my "Async Intro" talk, the `async` keyword does two things: it enables the `await` keyword and it splits up your method into a state machine. Each `await` becomes a potential point where execution yields: the method is paused, a continuation is attached to the `await`ed object, and the thread returns to its caller. Later when the `await`ed object completes, that continuation runs, and the method resumes executing. I'm not going into all the details such as on what thread the method resumes; details are elsewhere on my blog (and do not change with Runtime Async). It's the state machine that I'm interested in today.

With the .NET SDK I have installed right now, this .NET 11 code:

{% highlight csharp %}
async Task MyMethod()
{
    await Task.Delay(1);
}
{% endhighlight %}

is transformed into this (including the supporting state machine):

{% highlight csharp %}
[AsyncStateMachine(typeof(<MyMethod>d__9))]
private Task MyMethod()
{
    <MyMethod>d__9 stateMachine = default(<MyMethod>d__9);
    stateMachine.<>t__builder = AsyncTaskMethodBuilder.Create();
    stateMachine.<>1__state = -1;
    stateMachine.<>t__builder.Start(ref stateMachine);
    return stateMachine.<>t__builder.Task;
}

[StructLayout(LayoutKind.Auto)]
[CompilerGenerated]
private struct <MyMethod>d__9 : IAsyncStateMachine
{
    public int <>1__state;
    public AsyncTaskMethodBuilder <>t__builder;
    private TaskAwaiter <>u__1;

    private void MoveNext()
    {
        int num = <>1__state;
        try
        {
            TaskAwaiter awaiter;
            if (num != 0)
            {
                awaiter = Task.Delay(1).GetAwaiter();
                if (!awaiter.IsCompleted)
                {
                    num = (<>1__state = 0);
                    <>u__1 = awaiter;
                    <>t__builder.AwaitUnsafeOnCompleted(ref awaiter, ref this);
                    return;
                }
            }
            else
            {
                awaiter = <>u__1;
                <>u__1 = default(TaskAwaiter);
                num = (<>1__state = -1);
            }
            awaiter.GetResult();
        }
        catch (Exception exception)
        {
            <>1__state = -2;
            <>t__builder.SetException(exception);
            return;
        }
        <>1__state = -2;
        <>t__builder.SetResult();
    }

    [DebuggerHidden]
    private void SetStateMachine([Nullable(1)] IAsyncStateMachine stateMachine)
    {
        <>t__builder.SetStateMachine(stateMachine);
    }
}
{% endhighlight %}

If you squint a bit, you can see the original code: the initial state is `-1`, so the it calls `Task.Delay(1).GetAwaiter()` and if it is not completed, sets the state to `0`, wires up the continuation (`OnCompleted`), and returns. The next time `MoveNext` is called, it pulls the result off the awaiter, sets the state to `-2` (the terminal state), and passes the result (nothing or an exception) to the async method builder helper. More complex method bodies generate much more complex state machines.

The exact details aren't important; the takeaway is that this is complex code.

<div class="alert alert-info" markdown="1">
<i class="fa fa-hand-o-right fa-2x pull-left"></i>

One fun side note is that the state machine method is named `MoveNext`. I have my own theory about this, which has never been confirmed by anyone on the C# compiler team, so it's just my own musing. My guess is that whoever first was given the assignment to implement `async` took a look at the "transform this method into a state machine" request, and realized it was _very similar_ to a "transform this method into a state machine" operation _already in the compiler_ - namely, [iterator blocks](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/building-software/iterators?WT.mc_id=DT-MVP-5000058){:.alert-link}. This person then started with a copy/paste of that transformation code, which included `MoveNext` as [its "do the next thing" state machine method name](https://learn.microsoft.com/dotnet/api/system.collections.ienumerator.movenext?WT.mc_id=DT-MVP-5000058#system-collections-ienumerator-movenext){:.alert-link}, and so we ended up with `MoveNext` in the `async` state machine, even though that name is never exposed - just observed in stack traces.
</div>

Another takeaway of `async` code is that it does complicate developer tools quite considerably. It took several years to get Visual Studio (and Code), plus various decompilers, profilers, etc., to all be capable of handling `async` code in a way that wasn't painful. These days, the .NET runtime will even clean up exception stack traces for you automatically. Tip: if you're still on .NET Framework, I feel for you, and suggest you take a look at [Ben.Demystifier](https://github.com/benaadams/Ben.Demystifier) for similar stack trace cleanup helpers.

## What Runtime Async Does

Let's compile the same exact code in .NET 11, this time turning on Runtime Async:

{% highlight csharp %}
async Task MyMethod()
{
    await Task.Delay(1);
}
{% endhighlight %}

becomes:

{% highlight csharp %}
[MethodImpl(MethodImplOptions.Async)]
private Task MyMethod()
{
    AsyncHelpers.Await(Task.Delay(1));
    return;
}
{% endhighlight %}

Seriously, that's the whole method. No squinting necessary this time: the method calls `Task.Delay(1)` and the `await` is converted into a [method call](https://learn.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.asynchelpers?WT.mc_id=DT-MVP-5000058).

The `MethodImplOptions.Async` flag informs the runtime that it's responsible for managing this method. One aspect of this is the return value; `MyMethod` returns a `Task` but the `return` statement has no return value. The generated IL actually uses `ret` without a value on the stack to return; this _would_ be a stack underflow but the `MethodImplOptions.Async` flag ensures the runtime handles this method correctly.

## So What?

One of the benefits of Runtime Async is that it can allocate less. It won't necessarily _always_ allocate less, but in the common case of one `async` method calling another and doing very little else, it is possible that Runtime Async can just do away with the intermediate `Task` completely. Essentially, it is capable of determining whether you _could have_ used `ValueTask` and automatically just doing that for you. This is why I said in the introduction that Runtime Async tips the balance just slightly in favor of using `Task`: because it can automatically convert that to `ValueTask` in some cases (and I expect the scope of those cases to grow with future Runtime Async optimization improvements).

Another performance benefit of Runtime Async is that the JIT optimizer can "see" the code much more clearly. Previously, the C# compiler generated the state machine and the JIT compiler got that huge mess and had to try to optimize that. Now, the C# compiler generates much smaller code, e.g., with `await` just becoming `AsyncHelpers.Await`, and the JIT compiler can do much better optimization of the simpler code. Remember that the JIT compiler is under time constraints: it has to balance "optimize the code" with "this code needs to run now", so it has to have heuristics where it will just throw up its hands at complex code and just run it as-is. It's not hard to imagine an optimization that proves some fact before the `await` and applies that fact after the `await`; in the original code, that would be two different branches (across different invocations!) in a complex state machine; in the new code, the fact just has to cross a method boundary. In essence, the JIT now knows about `await` as a first-class operation, and should be able to optimize _around_ it much more efficiently.

A final performance benefit of Runtime Async is that the code is just plain smaller. This means less code in memory, fewer IL instructions, etc. Reducing code _size_ to this degree can have secondary performance benefits as well.

Runtime Async also has a non-performance benefit: the simpler code is much easier for developer tools to understand. Stack traces will be naturally clearer (both before and after exceptions are thrown), and future profilers, debuggers, etc, should have a much easier time supporting `async` code.

In summary, I expect Runtime Async to be more of a performance _leap_ than just an incremental optimization, edge cases notwithstanding. In the future, I expect many more Runtime Async optimizations, making `async` even better!
