```javascript
const createRadialChartJson = () => {

  var data = [];
  var value1 = 500;
  var value2 = 600;
  
  for(var i = 0; i < 12; i++){
    var date = new Date();
    date.setMonth(i, 1);
    value1 -= Math.round((Math.random() < 0.5 ? 1 : -1) * Math.random() * 50);
    value2 -= Math.round((Math.random() < 0.5 ? 1 : -1) * Math.random() * 50);
    data.push({ date: date.getTime(), value1: value1, value2: value2 });
  }

  const json = {
    refs: {
      data,
      xAxis: {
        type: "DateAxis",
        settings: {
          maxDeviation: 0.1,
          groupData: false,
          baseInterval: {
            timeUnit: 'month',
            count: 1
          },
          renderer: {
            type: "AxisRendererCircular",
            settings: {
              minGridDistance: 50
            }
          }
        }
      },
      yAxis: {
        type: "ValueAxis",
        settings: {
          renderer: {
            type: "AxisRendererRadial"
          }
        }
      }
    },
    type: "RadarChart",
    settings: {
      panX: false,
      panY: false,
      wheelX: "panX",
      wheelY: "zoomX",
      cursor: {
        type: "RadarCursor",
        settings: {
          behavior: "zoomX"
        },
        properties: {
          lineY: {
            settings: {
              visible: false
            },
          },
        },
      },
      scrollbarX: {
        type: "Scrollbar",
        settings: {
          orientation: "horizontal"
        }
      },
      scrollbarY: {
        type: "Scrollbar",
        settings: {
          orientation: "vertical"
        }
      },
    },
    properties: {
      xAxes: [
        "#xAxis",
      ],
      yAxes: [
        "#yAxis",
      ],
      series: [
        {
          type: "RadarLineSeries",
          settings: {
            name: "Series#1",
            xAxis: "#xAxis",
            yAxis: "#yAxis",
            valueYField: "value1",
            valueXField: "date",
            tooltip: {
              type: "Tooltip",
              settings: {
                labelText: "{valueY}"
              }
            },
          },
          properties: {
            data: "#data"
          }
        },
        {
          type: "RadarLineSeries",
          settings: {
            name: "Series#2",
            xAxis: "#xAxis",
            yAxis: "#yAxis",
            valueYField: "value2",
            valueXField: "date",
            tooltip: {
              type: "Tooltip",
              settings: {
                labelText: "{valueY}"
              }
            },
          },
          properties: {
            data: "#data"
          }
        }
      ]
    }
  };

  var root = am5.Root.new("radialjsonchart");
  root.setThemes([
    am5themes_Animated.new(root)
    // am5themes_Dark.new(root)
  ]);
  var parser = am5plugins_json.JsonParser.new(root);
  parser.parse(json, {
    parent: root.container
  }).then(function(chart) {
    // This kicks in when config is parsed
    chart.series.getIndex(0).appear(1000);
    chart.appear(1000, 100);
  });

};
```