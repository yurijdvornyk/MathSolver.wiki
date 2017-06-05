This is quick guide for writing problems and using them in the MathProblemSolver app.

# Intro

I created this project to simplify my life during working on my master's degree. Here it is a concrete app, but in several simple steps you can replace it with your own data and use it for your purposes.

The solution consists of 3 components:
* Development Kit -- small framework for writing your own mathematical problems.
* Problems Library -- library, where all my problems are stored. You will need to replace this project with yours one if you want to write your own problems.
* MathProblemSolver -- Desktop app, written with WPF, which is simple in use and provide rich functionality to work with problems.

Download and browse source code to understand better how these components works together.

# Writing custom mathematical problem

Assume that you have some mathematical problem that you would like to solve with the help of this project.

Download the sources or binaries of this solution, create new Class Library and add reference to ProblemSDK project to it. To make your problem part of ProblemSDK, just extend `Problem` class or implement `IProblem` interface. Actually, `Problem` is the class which lots of work do for you, you need just to add the code connected with calculations and there is no need to worry about the mechanism, how will it be processed.

So, start from this:

```c#
public class SampleProblem : Problem
{
}
```
At this point Visual Studio will tell you that your class does not implement all methods of its abstract ancestor. Click on the bulb near the warning and select "Implement Abstract class". All necessary methods will be generated. Also, let's create empty default constructor, which calls the same one from the super class. Now your class will look like this:

```c#
public class SampleProblem : Problem
{
    public SampleProblem(): base()
    {
    }

    protected override ProblemResult execute()
    {
        throw new NotImplementedException();
    }

    protected override void updateData()
    {
        throw new NotImplementedException();
    }
}
```
Now it's time to add some logic to our problem. Let's tabulate Sin or Cos mathematical function between given bounds. We will need to store these parameters:
* Function type: sin or cos.
* Left bound: `a`.
* Right bound: `b`.
* Number of divisions: `n`. We will divide [a, b] segment into `n` parts and have the list of segment points a=x<sub>0</sub><x<sub>1</sub><...<x<sub>n+1</sub>=b and calculate function value in these points.

So, let's create fields and add them as input parameters. Note, that fields and input parameters are bound in `updateData` method:

```c#
public class SampleProblem : Problem
{
    private string function;
    private double a;
    private double b;
    private int n;

    private Dictionary<string, Func<double, double>> functions = new Dictionary<string, Func<double, double>>()
    {
        { "Sin", x => Math.Sin(x) },
        { "Cos", x => Math.Cos(x) }
    };
    
    public SampleProblem(): base()
    {
        Name = "Function Tabulation";
        Equation = null; // You can add path to equation image in PNG, GIF or JPG

        IDataItem function = DataItemBuilder<ISingleChoice>
            .Create()
            .Name("function")
            .DefValue(new SingleChoice<string>(functions.Keys, new List<string>(functions.Keys)[0]))
            .Build();
        IDataItem a = DataItemBuilder<double>
            .Create()
            .Name("a")
            .Hint("Left bound")
            .Build();
        IDataItem b = DataItemBuilder<double>
            .Create()
            .Name("b")
            .Hint("Right bound")
            .Build();

        InputData.AddDataItem(function);
        InputData.AddDataItemAt(1, a);
        InputData.AddDataItemAt(2, b);
        InputData.AddDataItem("n", 100, true, x => x > 0);
    }

    protected override ProblemResult execute()
    {
        throw new NotImplementedException();
    }

    protected override void updateData()
    {
        function = InputData.GetValue<ISingleChoice>(0).GetValue().ToString();
        InputData.GetValue(1, out a);
        InputData.GetValue(2, out b);
        n = InputData.GetValue<int>(3);
    }
}
```

I tried to initialize input parameters and get velues from them in different ways to show you the flexibility of Problem SDK.

Finally, let's write the algorithm. Now our class will look like this:

```c#
public class SampleProblem : Problem
{
    private string function;
    private double a;
    private double b;
    private int n;

    private Dictionary<string, Func<double, double>> functions = new Dictionary<string, Func<double, double>>()
    {
        { "Sin", x => Math.Sin(x) },
        { "Cos", x => Math.Cos(x) }
    };
    
    public SampleProblem(): base()
    {
        Name = "Function Tabulation";
        Equation = null; // You can add path to equation image in PNG, GIF or JPG

        IDataItem function = DataItemBuilder<ISingleChoice>.Create().Name("function")
            .DefValue(new SingleChoice<string>(functions.Keys, new List<string>(functions.Keys)[0])).Build();
        IDataItem a = DataItemBuilder<double>.Create().Name("a").Hint("Left bound").Build();
        IDataItem b = DataItemBuilder<double>.Create().Name("b").Hint("Right bound").Build();

        InputData.AddDataItem(function);
        InputData.AddDataItemAt(1, a);
        InputData.AddDataItemAt(2, b);
        InputData.AddDataItem("n", 100, true, x => x > 0);
    }

    protected override ProblemResult execute()
    {
        double step = (b - a) / n;
        int pointsCount = n + 1;
        object[,] dataPoints = new object[pointsCount, 2];
        List<Chart2dPoint> chartPoints = new List<Chart2dPoint>();
        // Calculate values and save them to dataPoints matrix and chartPoints list
        for (int i = 0; i < pointsCount; i++)
        {
            double x = a + i * step;
            double y = functions[function](x);
            dataPoints[i, 0] = x;
            dataPoints[i, 1] = y;
            chartPoints.Add(new Chart2dPoint(x, y));
        }

        // Create ProblemResult and set values to it
        ProblemResult result = new ProblemResult();
        result.ResultData.Items.Add(ResultDataItem.Builder.Create().ColumnTitles("x", "y").Matrix(dataPoints).Build());

        ResultChart<Chart2dPoint> chart = new ResultChart<Chart2dPoint>("f(x)", new List<string>() { "x", "y" });
        chart.Items.Add(ResultChartItem<Chart2dPoint>.Builder.Create().Points(chartPoints).Build());
        result.ResultPlot.Charts.Add(chart);

        return result;
    }

    protected override void updateData()
    {
        function = InputData.GetValue<ISingleChoice>(0).GetValue().ToString();
        InputData.GetValue(1, out a);
        InputData.GetValue(2, out b);
        n = InputData.GetValue<int>(3);
    }
}
```

Here we have the tabulation problem solved. You may complain that we spend to much efforts on such simple task. Yes, it's true. But I created this framework for my specific purposes and for me it did the trick.

If you have more difficult problem, you can consider using this framework to simplify its solution process. Also, among being written with ProblemSDK, `SampleProblem` is a simple C# class, which means that you can use it anywhere you need it.

# Working with the problem from the application

Now it's time to see the results of what we have written. To add your problem to MathProblemSolver app, simply open `IntegralEquationsApp` project, then open class `IntegralEquationsApp.Data.AppData` and instantiate your problem as the item of `problems` list:

```c#
private static readonly List<IProblem> problems = new List<IProblem>()
{
    new SampleProblem()
};
```

That's it! Now try to run IntegralEquations project and you will see that your problem appeared in the selector int the top left part of the window:

![](https://fotoyurko.files.wordpress.com/2017/06/d0b7d0bdd196d0bcd0bed0ba-d0b5d0bad180d0b0d0bdd0b0-2017-06-05-20-48-00.png)

Select this problem and you will see the list of input parameters displayed. You can select, which function to use, type bounds and the number of divisions. Also, on the right you can see buttons, which are marked with `*` if the parameter is required and are enable if hint is available for that parameter. If parameter has a hint, you can move cursor on it and you will see description of the parameter as the hint. Moreover, if you click on this button, description will be shown in alert dialog.

Let's tabulate Cos function from 0 to 2π≈6.28. We will divide our segment into 100 parts. After setting input parameters, click on the triangle on the top of the screen.
You will see progress bar animation while problem is being processed. And when it is solved, check the solution on the right part of the screen -- either numeric, or chart representation.

![](https://fotoyurko.files.wordpress.com/2017/06/d0b7d0bdd196d0bcd0bed0ba-d0b5d0bad180d0b0d0bdd0b0-2017-06-05-21-22-26.png)