<img width="881" height="306" alt="image" src="https://github.com/user-attachments/assets/ceb42df6-ef52-4165-a216-30f2c6261a6b" />

```php
use Carbon\Carbon;

function generateData(Carbon $dateStart, int $count, array $yRange)
{
    $dateStart->subDays($count);

        $i = 0;
        $serie = [];
        while($i < $count){
            $serie[] = [
                $dateStart->addDays(1)->getTimestampMs(),
                floor(rand(...$yRange) * ($i / 50)),
            ];
            $i++;
        }

        return $serie;
}

function getSeries()
{
    return [
        Serie::make([
            'name' => 'Flies',
            'color' => 'var(--tblr-primary)',
            'data' => generateData(Carbon::now()->startOfMonth(), 185, [25, 50])
        ]),
        Serie::make([
            'name' => 'Spiders',
            'color' => 'var(--tblr-success)',
            'data' => generateData(Carbon::now()->startOfMonth(), 185, [5, 20])
        ])
    ];
}

$series = getSeries();

$selectionMin = $series[0]->getOption('data')[80][0];
$selectionMax = $series[0]->getOption('data')[120][0];

$chart = (new Builder())
    ->chart(
        Chart::make()
            ->id('insects-chart')
            ->type(ChartType::Line)
            ->height(230)
    )
    ->stroke(Stroke::make()->width(3)->curve(StrokeCurve::Smooth))
    ->serie($series)
    ->grid(
        Grid::make()
            ->strokeDashArray(4)
            ->yAxis(true)
    )
    ->markers(Markers::make()->hoverSize(0))
    ->xAxis(
        XAxis::make()
            ->type(XAxisType::Datetime)
            ->axisBorder(XAxis\AxisBorder::make()->color('var(--tblr-border-color)'))
            ->axisTicks(XAxis\AxisTicks::make()->color('var(--tblr-border-color)'))
            ->tickPlacement(XAxisTickPlacement::Between)
            ->tooltip(false)
    )->dataZoom(
        DataZoom::make()
            ->attributes(['class' => 'data-zoom-horizontal'])
            ->chartType(ChartType::Area)
            ->position(DataZoomPosition::Top)
            ->fill(
                Fill::make()
                    ->type(FillType::Gradient)
                    ->gradient(
                        Fill\Gradient::make()
                            ->opacityFrom(0.25)
                            ->opacityTo(0.05)
                            ->gradientToColors(['var(--tblr-primary)'])
                    )
            )
            ->selection(
                Chart\Selection::make()
                    ->fillColor('var(--tblr-primary)')
                    ->strokeColor('var(--tblr-primary)')
                    ->strokeWidth(2)
                    ->strokeOpacity(1)
                    ->strokeDashArray(0)
                    ->xAxisMin($selectionMin)
                    ->xAxisMax($selectionMax)
            )
    );

echo $chart->renderChart();
```