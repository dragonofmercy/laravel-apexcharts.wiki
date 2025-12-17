# Multiple Y‐Axis example

<img width="585" height="262" alt="image" src="https://github.com/user-attachments/assets/c29fa8df-210b-4c28-8dad-a5acaa334e09" />

```php
$chart = (new Builder())
    ->chart(
        Chart::make()
            ->id('stock-analysis-chart')
            ->type(ChartType::Line)
            ->stacked(false)
            ->height(240)
    )
    ->dataset([
        Serie::make([
            'name' => "Income",
            'color' => "rgba(var(--tblr-primary-rgb), .75)",
            'type' => ChartType::Column,
            'data' => [1.4, 2, 2.5, 1.5, 2.5, 2.8, 3.8, 4.6]
        ]),
        Serie::make([
            'name' => "Cashflow",
            'color' => "rgba(var(--tblr-success-rgb), .75)",
            'type' => ChartType::Column,
            'data' => [1.1, 3, 3.1, 4, 4.1, 4.9, 6.5, 8.5]
        ]),
        Serie::make([
            'name' => "Revenue",
            'color' => "rgba(var(--tblr-warning-rgb), 1)",
            'type' => ChartType::Line,
            'data' => [20, 29, 37, 36, 44, 45, 50, 58]
        ]),
    ])
    ->stroke(Stroke::make()->width([1, 1, 4])->lineCap(StrokeLineCap::Round))
    ->grid(
        Grid::make()
            ->strokeDashArray(4)
            ->padding(top: -4)
            ->xAxis()
            ->yAxis()
    )
    ->dataLabels(false)
    ->xAxis(
        XAxis::make()
            ->axisBorder(XAxis\AxisBorder::make()->color('var(--tblr-border-color)'))
            ->axisTicks(XAxis\AxisTicks::make()->color('var(--tblr-border-color)'))
            ->categories([2009, 2010, 2011, 2012, 2013, 2014, 2015, 2016])
            ->tooltip(false)
    )
    ->yAxis(YAxis::make()->seriesName('Income'))
    ->yAxis(
        YAxis::make()
            ->seriesName('Cashflow')
            ->opposite()
            ->axisBorder(
                YAxis\AxisBorder::make()->color('var(--tblr-success)')
            )
            ->axisTicks(
                YAxis\AxisTicks::make()->color('var(--tblr-success)')
            )->labels(
                YAxis\Labels::make()->colors(array('var(--tblr-success)'))
            )
    )
    ->yAxis(
        YAxis::make()
            ->seriesName('Revenue')
            ->opposite()
            ->axisBorder(
                YAxis\AxisBorder::make()->color('var(--tblr-warning)')
            )->axisTicks(
                YAxis\AxisTicks::make()->color('var(--tblr-warning)')
            )->labels(
                YAxis\Labels::make()->colors(array('var(--tblr-warning)'))
            )
    )
    ->tooltip(
        Tooltip::make()
            ->fixed(Tooltip\Fixed::make()
                ->position(TooltipFixedPosition::TopLeft)
                ->offsetX(36)
            )
    )
    ->legend(Legend::make()
        ->markersShape(MarkerShape::Circle)
        ->markersStrokeWidth(0)
        ->markersOffsetX(-8)
        ->itemMargin(16)
    );

echo $chart->renderChart();
```
