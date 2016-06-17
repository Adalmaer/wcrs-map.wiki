## createSystems()/createSidebar()
	SELECT 
	system_id, 
	system_name, 
	system_x, 
	system_y, 
	system_z, 
	faction_id, 
	q.quadrant_id, 
	quadrant_x, 
	quadrant_y, r.sector_id, 
	r.sector_name

	FROM wcrs_system s, 
	wcrs_quadrant q, 
	wcrs_sector r

	WHERE
	s.quadrant_id=q.quadrant_id
	AND 
	q.sector_id = r.sector_id

## createFleets()
	SELECT 
	system_x, 
	system_y, 
	system_z, 
	quadrant_x, 
	quadrant_y, 
	fleet_id, 
	fleet_name,
	f.faction_id, 
	fleet_image

	FROM wcrs_system s, 
	wcrs_quadrant q, 
	wcrs_fleet f

	WHERE
	s.quadrant_id=q.quadrant_id
	AND
	s.system_id = f.system_id

## createJumps()
	SELECT
	s1.system_x, 
	s1.system_y, 
	q1.quadrant_x,
	q1.quadrant_y,
	s2.system_x, 
	s2.system_y,
	q2.quadrant_x,
	q2.quadrant_y


	FROM 
	wcrs_system  s1, 
	wcrs_jump j, 
	wcrs_system s2,
	wcrs_quadrant q1,
	wcrs_quadrant q2

	WHERE 
	s1.system_id = j.system_id_1
	AND 
	s1.quadrant_id = q1.quadrant_id
	AND 
	s2.system_id = j.system_id_2
	AND
	s2.quadrant_id = q2.quadrant_id