**Format type: json**

Example 1
``` json
{
  "structured_workout": [
    {
      "intensity_type": "warmup",
      "step_duration_type": "duration",
      "step_duration_value": 600,
      "type": "step",
      "target_type": "power",
      "target_value_min": 200,
      "target_value_max": 250,
      "open_duration": true,
      "comment": "Hello world\nFrom API"
    },
    {
      "type": "repetition",
      "value": 3,
      "steps": [
        {
          "intensity_type": "active",
          "step_duration_type": "duration",
          "step_duration_value": 180,
          "type": "step",
          "target_type": "power",
          "target_value_min": 300,
          "target_value_max": 350
        },
        {
          "intensity_type": "rest",
          "step_duration_type": "duration",
          "step_duration_value": 180,
          "type": "step",
          "target_type": "no_target"
        }
      ]
    },
    {
      "intensity_type": "cooldown",
      "step_duration_type": "distance",
      "step_duration_value": 5000,
      "type": "step",
      "target_type": "heartrate",
      "target_value_min": 100,
      "target_value_max": 150,
      "open_duration": true
    }
  ]
}
```

1. Valid Enum Values
   * intensity_type: 
     * warmup
     * cooldown
     * active
     * rest
     * ramp_up
     * ramp_down

   * step_duration_type:
     * duration
     * distance

   * type:
     * repetition
     * step

   * target_type
     * pace
     * speed
     * power
     * heartrate
     * no_target

2. Units

|||
|----------|:-------------:|
| step_duration_value |  meter or second |
| heartrate |    bpm   |
| power | W |
| speed | km/h |
| pace | mps (meters/s)|
| cadence | rpm |

3. Notes

   * **step_duration_value** values are integers.
   * If target_type is not "no_target", target_value_max is mandatory, but target_value_min is optional. If both target_value_min and target_value_max are completed, target will be a range of [target_value_min, target_value_max], otherwise it will be a target of target_value_max
   * For open duration steps you can add "open_duration" : true to a step.
   * You can add linebreaks on the comment field with \n

     




 


