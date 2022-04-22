**Format type: json**

Example 1
``` json
{
  "structured_workout": [
    {
      "intensity_type": "WarmUp",
      "step_duration_type": "Duration",
      "step_duration_value": 600,
      "type": "Step",
      "target_type": "Power",
      "target_value_min": 200,
      "target_value_max": 250,
      "open_duration": true
    },
    {
      "type": "Repetition",
      "value": 3,
      "steps": [
        {
          "intensity_type": "Active",
          "step_duration_type": "Duration",
          "step_duration_value": 180,
          "type": "Step",
          "target_type": "Power",
          "target_value_min": 300,
          "target_value_max": 350
        },
        {
          "intensity_type": "Rest",
          "step_duration_type": "Duration",
          "step_duration_value": 180,
          "type": "Step",
          "target_type": "NoTarget"
        }
      ]
    },
    {
      "intensity_type": "CoolDown",
      "step_duration_type": "Distance",
      "step_duration_value": 5000,
      "type": "Step",
      "target_type": "Heartrate",
      "target_value_min": 100,
      "target_value_max": 150,
      "open_duration": true
    }
  ]
}
```



1. Valid Enum Values
   * intensity_type: 
     * WarmUp
     * CoolDown
     * Active
     * Rest
     * RampUp
     * RampDown

   * step_duration_type:
     * Duration
     * Distance

   * type:
     * Repetition
     * Step

   * target_type
     * Pace
     * Speed
     * Power
     * Heartrate
     * NoTarget

2. Units

   * step_duration_value is in meter or second
   * Heart Rate in bpm
   * Power in watt
   * Speed in kilometer per hour
   * Pace in meter per second
   * Cadence in rpm

3. Notes

   * step_duration_value values are integers.
   * If target_type is not "NoTarget", target_value_max is mandatory, but target_value_min is optional. If both target_value_min and target_value_max are completed, target will be a range of [target_value_min, target_value_max], otherwise it will be a target of target_value_max
   * For open duration steps you can add "open_duration" : true to a step.

     




 


