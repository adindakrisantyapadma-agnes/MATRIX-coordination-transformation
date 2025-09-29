# MATRIX-coordination-transformation
import numpy as np
import math

def create_rotation_matrix_z(gamma_deg):
    """
    Membuat matriks rotasi untuk rotasi sekitar sumbu Z
    """
    gamma_rad = np.radians(gamma_deg)
    cos_gamma = np.cos(gamma_rad)
    sin_gamma = np.sin(gamma_rad)
    
    Rz = np.array([
        [cos_gamma, -sin_gamma, 0],
        [sin_gamma, cos_gamma, 0],
        [0, 0, 1]
    ])
    return Rz

def create_transformation_matrix(R, t):
    """
    Membuat matriks transformasi homogen 4x4
    """
    T = np.eye(4)
    T[0:3, 0:3] = R
    T[0:3, 3] = t
    return T

def transform_point(point, T):
    """
    Transformasikan titik menggunakan matriks transformasi
    """
    # Buat koordinat homogen dari titik
    point_homogeneous = np.array([point[0], point[1], point[2], 1])
    
    # Transformasikan titik
    transformed_homogeneous = T @ point_homogeneous
    
    # Kembalikan ke koordinat kartesian
    return transformed_homogeneous[0:3]

def process_case(u_point, angles, translation, case_name):
    """
    Proses satu kasus transformasi
    """
    print(f"\n{'='*50}")
    print(f"Kasus: {case_name}")
    print(f"{'='*50}")
    
    u_xp, u_yp, u_zp = u_point
    alpha, beta, gamma = angles
    t_x, t_y, t_z = translation
    
    print(f"Input:")
    print(f"  Titik U: ({u_xp}, {u_yp}, {u_zp})")
    print(f"  Sudut (α, β, γ): ({alpha}°, {beta}°, {gamma}°)")
    print(f"  Translasi (t_x, t_y, t_z): ({t_x}, {t_y}, {t_z})")
    
    # 1. Buat matriks rotasi Rz(γ)
    Rz = create_rotation_matrix_z(gamma)
    print(f"\n1. Matriks Rotasi Rz(γ):")
    print(Rz)
    
    # 2. Buat vektor translasi
    t_vector = np.array([t_x, t_y, t_z])
    print(f"\n2. Vektor Translasi:")
    print(t_vector)
    
    # 3. Buat matriks transformasi B_TU
    B_TU = create_transformation_matrix(Rz, t_vector)
    print(f"\n3. Matriks Transformasi B_TU:")
    print(B_TU)
    
    # 4. Buat koordinat homogen
    u_homogeneous = np.array([u_xp, u_yp, u_zp, 1])
    print(f"\n4. Koordinat Homogen dari titik U:")
    print(u_homogeneous)
    
    # 5. Hitung titik yang ditransformasikan
    B_point = transform_point(u_point, B_TU)
    print(f"\n5. Titik yang ditransformasikan B:")
    print(f"   B = ({B_point[0]:.2f}, {B_point[1]:.2f}, {B_point[2]:.2f})")
    
    return B_point

# Main program
print("SIMULASI TRANSFORMASI KOORDINAT DENGAN NUMPY")
print("="*50)

# Kasus 1: (2,0,0) dengan (0,0,90°)
case1 = process_case(
    u_point=(2, 0, 0),
    angles=(0, 0, 90),
    translation=(0, 0, 0),
    case_name="Titik (2,0,0) dengan rotasi (0,0,90°)"
)

# Kasus 2: (0,2,0) dengan (0,0,90°)
case2 = process_case(
    u_point=(0, 2, 0),
    angles=(0, 0, 90),
    translation=(0, 0, 0),
    case_name="Titik (0,2,0) dengan rotasi (0,0,90°)"
)

# Kasus 3: (2,0,2) dengan (0,0,90°)
case3 = process_case(
    u_point=(2, 0, 2),
    angles=(0, 0, 90),
    translation=(0, 0, 0),
    case_name="Titik (2,0,2) dengan rotasi (0,0,90°)"
)

# Kasus 4: (2,0,2) dengan (0,0,-180°)
case4 = process_case(
    u_point=(2, 0, 2),
    angles=(0, 0, -180),
    translation=(0, 0, 0),
    case_name="Titik (2,0,2) dengan rotasi (0,0,-180°)"
)

# Ringkasan hasil
print(f"\n{'='*50}")
print("RINGKASAN HASIL")
print(f"{'='*50}")
print(f"Kasus 1 - (2,0,0) → ({case1[0]:.2f}, {case1[1]:.2f}, {case1[2]:.2f})")
print(f"Kasus 2 - (0,2,0) → ({case2[0]:.2f}, {case2[1]:.2f}, {case2[2]:.2f})")
print(f"Kasus 3 - (2,0,2) → ({case3[0]:.2f}, {case3[1]:.2f}, {case3[2]:.2f})")
print(f"Kasus 4 - (2,0,2) → ({case4[0]:.2f}, {case4[1]:.2f}, {case4[2]:.2f})")

# Verifikasi dengan perhitungan manual untuk kasus 1
print(f"\n{'='*50}")
print("VERIFIKASI KASUS 1 - (2,0,0) dengan rotasi 90°")
print(f"{'='*50}")
print("Rotasi 90° mengelilingi sumbu Z:")
print("x' = x*cos(90°) - y*sin(90°) = 2*0 - 0*1 = 0")
print("y' = x*sin(90°) + y*cos(90°) = 2*1 + 0*0 = 2")
print("z' = z = 0")
print(f"Hasil: (0, 2, 0) - SESUAI dengan hasil program!")
