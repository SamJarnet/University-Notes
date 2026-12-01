old method
```

semi_major_axis, eccentricity, periapsis_orientation = self.physics.get_orbital_parameters(0)

  

if semi_major_axis <= 0 or eccentricity >= 0.99:

print(semi_major_axis, eccentricity)

return -5.0, True

  

orbit_a = self.physics.calculate_orbit(semi_major_axis, eccentricity, periapsis_orientation, 100)

rms_difference = self.physics.calculate_difference_in_orbits(orbit_a, self.target_orbit)

  

orbit_improvement = (self.previous_rms_difference - rms_difference) / self.orbit_error_scale

  

# # punish error

# reward = 20.0 *improvement - 0.5 * normalised_error

  

#theta = self.physics.get_true_anomaly(0)

#periapsis_efficiency = (1 + eccentricity * np.cos(theta)) / (1 + eccentricity)

  

# # punish fuel use

# if action != 0:

# fuel_cost = 0.175

# # if action == 1 or action == 2:

# # fuel_cost *= (1 - 0.5 * periapsis_efficiency)

# reward -= fuel_cost

# self.previous_normalised_error = normalised_error
```

```
target_semi_major_axis, target_eccentricity, target_periapsis_orientation = self.target_orbit_parameters

  

# orbital parameter weights

W_semi_major_axis = 1

W_eccentricity = 1

W_periapsis_orientation = 0.5

  

# error tolarences

tau_semi_major_axis = 0.01

tau_eccentricity = 0.01

tau_periapsis_orientation = 0.1

  

# calculate errors

semi_major_axis_error = W_semi_major_axis * self.physics.get_semi_major_axis_error(semi_major_axis, target_semi_major_axis, tau_semi_major_axis)

eccentricity_error = W_eccentricity * self.physics.get_eccentricity_error(eccentricity, target_eccentricity, tau_eccentricity)

periapsis_orientation_error = W_periapsis_orientation * self.physics.get_periapsis_orientation_error(periapsis_orientation, target_periapsis_orientation, tau_periapsis_orientation)

  

orbit_error = semi_major_axis_error + eccentricity_error + periapsis_orientation_error * self.physics.get_reduced_orientation_penalty(eccentricity, target_eccentricity)

improvement = self.previous_orbit_error - orbit_error

  

# fuel punishment

W_progress = 5.0

W_orbit_progress = 10.0

W_fuel = 2.0

if action != 0:

fuel_cost = 1/self.max_burns

else:

fuel_cost = 0

  

#Solomon, A. and Păduraru, C. (2025). Collision Avoidance and Return Manoeuvre Optimisation for Low-Thrust Satellites Using Reinforcement Learning

reward = W_progress * improvement + W_orbit_progress * orbit_improvement - orbit_error - W_fuel * fuel_cost

  

self.previous_orbit_error = orbit_error

self.previous_rms_difference = rms_difference

  

return reward, False
```

new method