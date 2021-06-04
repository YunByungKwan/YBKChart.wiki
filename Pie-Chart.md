# Pie Chart
This page describes the usage and principles of the PieChart.<br>
<img src="https://user-images.githubusercontent.com/51109517/120685984-75e8b900-c4db-11eb-90be-e490c33fdea5.jpg" width=300 height=300/>
<br>
<br>

## :warning: Warning
The following are precautions when using the PieChart.

- Set `layout_width` and `layout_height` equal. You will meet an exception if they are different.
- Set specific values for width and height. For example, `layout_width="300dp"` and `layout_height="300dp"`

## How to use
The simple usage is as follows.<br>

<B>activity_main.xml></B>
```xml
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <com.kwancorp.ybkchart.piechart.PieChart
        android:id="@+id/pieChart"
        android:layout_width="300dp"
        android:layout_height="300dp"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

</androidx.constraintlayout.widget.ConstraintLayout>
```
<br>
<B>MainActivity.kt></B>

```kotlin
class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        val pieChart = findViewById<PieChart>(R.id.pieChart)
        val list = mutableListOf(
            Item("Java", 1F),
            Item("Kotlin", 1F),
            Item("Python", 1F),
            Item("C++", 1F),
            Item("C", 1F),
            Item("JavaScript", 1F),
            Item("CSS", 1F),
            Item("HTML", 2F)
        )
        pieChart.setItems(list)
        pieChart.setBorderWidth(2F)
        pieChart.setItemTextSize(25F)
        pieChart.setHeight(100F)
    }
}
```
## Method
|Public methods||
|:---:|:---|
|Unit|setItems(list: MutableList<Item>)<br>Set the item of the pie chart.|
|Unit|setCircleColor(color: Int)<br>Set the color of PieChart's top face.|
|Unit|setSideColor(color: Int)<br>Set the color of PieChart's side face.|
|Unit|setBorderWidth(stroke: Float)<br>Set the width of PieChart's stroke.|
|Unit|setBorderColor(color: Int)<br>Set the color of PieChart's border.|
|Unit|setItemTextSize(size: Float)<br>Set the size of PieChart's text.|
|Unit|setItemTextColor(color: Int)<br>Set the color of PieChart's text.|
|Unit|setHeight(pieHeight: Float)<br>Set the height of PieChart.|
  
## Process
The process by which PieChart is shown on the screen is as follows.

1. drawPieChart(canvas)<br>
  - drawSideOfPieChart(canvas)
    - drawBottomBorderOfSideOfPieChart(canvas)
    - fillSideOfPieChartWithArc(canvas)
    - drawBorderOfSideOfPieChart(canvas)
  - drawTopOfPieChart(canvas)
    - fillTopOfPieChartWithArc(canvas)
    - drawBorderOfTopOfPieChart(canvas)
2. drawTextOfPieChart(canvas)<br>

<B>The process of being drawn</B>

<img src="https://user-images.githubusercontent.com/51109517/120698054-7a1bd300-c4e9-11eb-8411-cbdb2a99eb16.jpg" width=150 height=150 />
<img src="https://user-images.githubusercontent.com/51109517/120698064-7b4d0000-c4e9-11eb-8b91-00cf0bcab9f0.jpg" width=150 height=150 />
<img src="https://user-images.githubusercontent.com/51109517/120698067-7c7e2d00-c4e9-11eb-8efb-d7754ac00f54.jpg" width=150 height=150 />
<img src="https://user-images.githubusercontent.com/51109517/120698070-7daf5a00-c4e9-11eb-9057-258e0779731d.jpg" width=150 height=150 />
<img src="https://user-images.githubusercontent.com/51109517/120698072-7ee08700-c4e9-11eb-8dc9-6ea707943bcf.jpg" width=150 height=150 />
<img src="https://user-images.githubusercontent.com/51109517/120698080-80aa4a80-c4e9-11eb-80e5-24c6979e4259.jpg" width=150 height=150 />

## Principle
A little mathematical knowledge is used to draw the PieChart.<br>
- To find the coordinates of the text
  ```kotlin
  val startX = centerX + (radius*2/3 * cos((offset + item.value/2) * Constants.RADIAN))
  val startY = centerY + (radius*2/3 * sin((offset + item.value/2) * Constants.RADIAN))
  ```
- To find the coordinates of the arc's endpoints.

  ![image](https://user-images.githubusercontent.com/51109517/120827636-9c1f5f00-c596-11eb-8a3f-c8c6087c12c7.png)

  The end point of the arc was obtained by solving the equation of ellipse and the equation of the first order function.
  ```kotlin
  val alpha = offset * Constants.RADIAN
  val beta = (offset + item.value) * Constants.RADIAN

  val alphaSign = if(offset in 90.0..270.0) -1F else 1F
  val betaSign = if(offset + item.value in 90.0..270.0) -1F else 1F

  val sX1 = centerX + alphaSign * (1 / sqrt((1/(a * a)) + ((tan(alpha) * tan(alpha)) / (b * b))))
  val sY1 = centerY + alphaSign * (tan(alpha) / sqrt((1/(a * a)) + ((tan(alpha) * tan(alpha)) / (b * b))))
  val sX2 = centerX + betaSign * (1 / sqrt((1/(a * a)) + ((tan(beta) * tan(beta)) / (b * b))))
  val sY2 = centerY + betaSign * (tan(beta) / sqrt((1/(a * a)) + ((tan(beta) * tan(beta)) / (b * b))))
  ```
