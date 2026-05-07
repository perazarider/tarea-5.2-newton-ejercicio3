
import numpy as np
import matplotlib.pyplot as plt

# Datos experimentales (Velocidad V vs Coeficiente de arrastre Ca)
x_points = np.array([10, 20, 30, 40, 50, 60])   # Velocidad (m/s)
y_points = np.array([0.32, 0.30, 0.28, 0.27, 0.26, 0.25])  # Coeficiente de arrastre

# Función para calcular las diferencias divididas de Newton
def diferencias_divididas(x_points, y_points):
    n = len(x_points)
    coef = np.copy(y_points).astype(float)
    for j in range(1, n):
        coef[j:n] = (coef[j:n] - coef[j-1:n-1]) / (x_points[j:n] - x_points[0:n-j])
    return coef

# Evaluación del polinomio de Newton
def newton_interpolation(x_eval, x_points, coef):
    n = len(coef)
    resultado = coef[0]
    producto = 1.0
    for i in range(1, n):
        producto *= (x_eval - x_points[i-1])
        resultado += coef[i] * producto
    return resultado

# Calcular coeficientes
coef = diferencias_divididas(x_points, y_points)

# Punto a evaluar
x_eval = 35
y_eval = newton_interpolation(x_eval, x_points, coef)

print(f"Coeficiente de arrastre estimado a V = {x_eval} m/s: {y_eval:.4f}")

# Gráfica de la interpolación
x_vals = np.linspace(min(x_points), max(x_points), 200)
y_vals = [newton_interpolation(x, x_points, coef) for x in x_vals]

plt.figure(figsize=(8,5))
plt.plot(x_vals, y_vals, label="Polinomio de Newton", color="blue")
plt.scatter(x_points, y_points, color="red", label="Datos originales")
plt.scatter(x_eval, y_eval, color="green", marker="x", s=100, label=f"Interpolación en {x_eval} m/s")
plt.xlabel("Velocidad (m/s)")
plt.ylabel("Coeficiente de arrastre (Ca)")
plt.title("Interpolación de Newton - Coeficiente de arrastre en aerodinámica")
plt.legend()
plt.grid(True)
plt.tight_layout()
plt.savefig("coeficiente_arrastre_newton.png")
plt.show()
