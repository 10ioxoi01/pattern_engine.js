# pattern_engine.js

function analyze(data) {
  let result = {};

  if (data.energy < 50 && data.stress > 70) {
    result.state = "Desequilibrio";
    result.pattern = "Fatiga + Estrés alto";
    result.options = [
      "Descansar",
      "Continuar (riesgo de desgaste)",
      "Reducir carga"
    ];
  }

  return qué es un patrón
cómo se detecta
cómo se muestra
