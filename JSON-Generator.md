Used https://www.json-generator.com/# to generate data for JSON

**Code:**
```
[
  '{{repeat(50)}}',
  {
    id: '{{index(6)}}',
    name: '{{firstName()}} {{surname()}}',
    position: function (tags) {
      var positions = ['Server', 'Server', 'Server', 'Cook', 'Cook', 'Cook', 'Chef', 'Assistant Manager'];
      return positions[tags.integer(0, positions.length - 1)];
    },
    applied: '{{date(new Date(2016, 4, 10), new Date(2017, 12, 30), "MM/dd/YY")}}',
    experience: '{{integer(0, 5)}}',
    availability: {
      M: '{{integer(0, 3)}}',
      T: '{{integer(0, 3)}}',
      W: '{{integer(0, 3)}}',
      Th: '{{integer(0, 3)}}',
      F: '{{integer(0, 3)}}',
      S: '{{integer(0, 3)}}',
      Su: '{{integer(0, 3)}}'
    },
    questions: [
      {
        text: "Are you authorized to work in the United States?",
        answer: function (tags) {
          var answers = ['Yes', 'No'];
          return answers[tags.integer(0, answers.length - 1)];
        }
      },
      {
        text: "Do you require visa sponsorship?",
        answer: function (tags) {
            var answers = ['Yes', 'No'];
            return answers[tags.integer(0, answers.length - 1)];
          }
      },
      {
        text: "Have you ever been convicted of a felony?",
        answer: function (tags) {
            var answers = ['Yes', 'No'];
            return answers[tags.integer(0, answers.length - 1)];
        }
      }
    ]   
  }
]
```
