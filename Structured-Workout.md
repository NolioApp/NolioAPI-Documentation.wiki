**Format type: json**

``` json
{
  "StructuredWorkout": [
    {
      "IntensityType": "WarmUp",
      "StepDurationType": "Duration",
      "StepDurationValue": 600,
      "Type": "Step",
      "TargetType": "Power",
      "TargetValueMin": "200",
      "TargetValueMax": "250",
      "OpenDuration": true
    },
    {
      "Type": "Repetition",
      "Value": "3",
      "Steps": [
        {
          "IntensityType": "Active",
          "StepDurationType": "Duration",
          "StepDurationValue": 180,
          "Type": "Step",
          "TargetType": "Power",
          "TargetValueMin": "300",
          "TargetValueMax": "350"
        },
        {
          "IntensityType": "Rest",
          "StepDurationType": "Duration",
          "StepDurationValue": 180,
          "Type": "Step",
          "TargetType": "NoTarget"
        }
      ]
    },
    {
      "IntensityType": "CoolDown",
      "StepDurationType": "Distance",
      "StepDurationValue": 5000,
      "Type": "Step",
      "TargetType": "Heartrate",
      "TargetValueMin": "100",
      "TargetValueMax": "150",
      "OpenDuration": true
    }
  ]
}
```



1. Valid Enum Values
   * IntensityType: 
     * WarmUp
     * CoolDown
     * Active
     * Rest
     * RampUp
     * RampDown

   * StepDurationType:
     * Duration
     * Distance

   * Type:
     * Repetition
     * Step

   * TargetType
     * Pace
     * Speed
     * Power
     * Heartrate
     * NoTarget

2. Units

   * StepDurationValue is in meter or second
   * Heart Rate in bpm
   * Power in watt
   * Speed in meter per second
   * Pace in meter per second
   * Cadence in rpm

3. Notes

   * StepDurationValue values are integers.
   * If TargetType is not "NoTarget", TargetValueMin is mandatory, but TargetValueMin is optional. If both TargetValueMin and TargetValueMax are completed, target will be a range of [TargetValueMin, TargetValueMax], otherwise it will be a target of TargetValueMax
   * For open duration steps you can add "OpenDuration" : true to a step.

     




 


